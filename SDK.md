# .NET SDK

ErtisAuth comes with two .NET libraries:

| Package | What it does |
|---|---|
| `ErtisAuth.Sdk` | A typed client for the ErtisAuth REST API: sign-in, tokens, users, roles, applications, hooks… |
| `ErtisAuth.Sdk.AspNetCore` | Protects **your own** ASP.NET Core APIs with ErtisAuth tokens and permissions, using attributes. Includes `ErtisAuth.Sdk`. |

Both target .NET 10.

## Configuration

Add an `ErtisAuth` section to your `appsettings.json`:

```json
{
	"ErtisAuth": {
		"BaseUrl": "https://auth.example.com",
		"MembershipId": "66f1c0d2a4b5c6d7e8f90123",
		"BasicTokenCacheTTL": 60
	}
}
```

| Setting | Required | Description |
|---|---|---|
| `BaseUrl` | yes | The absolute `http` or `https` URL of ErtisAuth, including any path prefix. |
| `MembershipId` | yes | The membership your application belongs to. |
| `BasicTokenCacheTTL` | no | Seconds for which a verified Basic token is cached by your API (`ErtisAuth.Sdk.AspNetCore`). `0` or omitted disables the cache. |

Invalid settings stop the application at startup with a message that lists every problem.

The settings can also be given in code, in which case no configuration file is read:

```csharp
builder.Services.AddErtisAuth(options =>
{
	options.BaseUrl = "https://auth.example.com";
	options.MembershipId = "66f1c0d2a4b5c6d7e8f90123";
});
```

Or from another configuration section: `builder.Services.AddErtisAuth("Identity")`.

---

## Protecting endpoints

### Setup

```csharp
using ErtisAuth.Sdk.AspNetCore.Extensions;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddErtisAuth();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

### Attributes

The attributes are in the `ErtisAuth.Extensions.Authorization.Attributes` namespace.

| Attribute | On | Meaning |
|---|---|---|
| `[Authorized]` | controller or action | A valid token **and** the permission described by the rbac attributes are required. |
| `[SelfAuthorized]` | action | A valid token is required; the action checks the permission itself. Overrides `[Authorized]` of the controller. |
| `[Unauthorized]` | action | Public: no token is needed. Overrides `[Authorized]` of the controller. |
| `[RbacResource("orders")]` | controller or action | The `resource` segment. |
| `[RbacAction("approve")]` or `[RbacAction(Rbac.CrudActions.Read)]` | action | The `action` segment. |
| `[RbacObject("{id}")]` | action | The `object` segment, usually the id from the route. `*` when omitted. |
| `[RbacSubject("…")]` | action | The `subject` segment. The caller's id when omitted, which is what you want almost always. |

An attribute on the action takes precedence over the same attribute on the controller.

```csharp
using ErtisAuth.Core.Models.Roles;
using ErtisAuth.Extensions.Authorization.Attributes;
using ErtisAuth.Sdk.AspNetCore.Extensions;

[ApiController]
[Route("orders")]
[Authorized]
[RbacResource("orders")]
public class OrdersController : ControllerBase
{
	// Requires "orders.read"
	[HttpGet]
	[RbacAction(Rbac.CrudActions.Read)]
	public IActionResult List() { … }

	// Requires "orders.read.{id}" (granted by "orders.read" too)
	[HttpGet("{id}")]
	[RbacAction(Rbac.CrudActions.Read)]
	[RbacObject("{id}")]
	public IActionResult Get(string id) { … }

	// A custom action: requires "orders.approve.{id}"
	[HttpPost("{id}/approve")]
	[RbacAction("approve")]
	[RbacObject("{id}")]
	public IActionResult Approve(string id)
	{
		var utilizer = this.GetUtilizer();
		// utilizer.Id, utilizer.Username, utilizer.Role, utilizer.Type (User or Application)…
		…
	}

	// Public
	[HttpGet("statuses")]
	[Unauthorized]
	public IActionResult Statuses() { … }
}
```

### What happens on a request

For a **Bearer** token, the SDK:

1. calls ErtisAuth's `/whoami` to authenticate the token,
2. calls `/roles/check-permission` with the expression built from the attributes, which applies the role, the user's own permissions and the token's scopes.

For a **Basic** token, it reads the application from ErtisAuth with the token itself (which authenticates it) and checks the permission the same way. With `BasicTokenCacheTTL`, a verified Basic token is cached for that many seconds, which saves the calls but delays the effect of a secret rotation by up to that time.

| Response of your API | When |
|---|---|
| `401` with an ErtisAuth error body | No token, unsupported token type, or an invalid, expired or revoked token |
| `403 AccessDenied` | The token is valid but the permission is missing |
| `503 AuthenticationServiceUnavailable` | ErtisAuth could not be reached or answered with an error. Clients should retry, not sign the user out. |

### Placeholders

The rbac attribute values can contain placeholders, resolved for each request:

| Placeholder | Source |
|---|---|
| `{id}` or `{route::id}` | A route value |
| `{query::id}` | A query string parameter |
| `{header::X-Tenant}` | A request header |
| `{env::REGION}` | An environment variable |

```csharp
[HttpGet("reports")]
[RbacAction(Rbac.CrudActions.Read)]
[RbacObject("{query::reportId}")]
public IActionResult Report([FromQuery] string reportId) { … }
```

Rules that keep the check and the action looking at the same thing:

- a `query`, `header` or `env` placeholder that can't be resolved denies the request; a route placeholder whose value is missing is kept as written;
- a resolved value of `*`, or one that contains dots (`%2E`), whitespace or control characters, denies the request;
- `[RbacSubject]` can't use client-controlled sources (`query`, `header`).

### Compile-time checks

`ErtisAuth.Sdk.AspNetCore` includes a Roslyn analyzer that reports placeholder mistakes while you build:

| Diagnostic | Problem |
|---|---|
| `ERTISAUTH601` | The placeholder is not a route parameter of the action |
| `ERTISAUTH602` | The placeholder names an unknown source (only `route`, `query`, `header` and `env` exist) |
| `ERTISAUTH603` | `[RbacSubject]` reads from a client-controlled source |

### The caller

Inside an action, `this.GetUtilizer()` returns the authenticated caller: a user or an application, with `Id`, `Username`, `Role`, `Permissions`, `Forbidden`, `MembershipId`, `Type`, `Token` and `TokenType`.

---

## Calling the ErtisAuth API

Register the client alone (without the ASP.NET Core integration) with `ErtisAuth.Sdk`:

```csharp
using ErtisAuth.Sdk.Extensions;

builder.Services.AddErtisAuth();
```

Then inject the services you need:

| Service | Methods |
|---|---|
| `IAuthenticationService` | `GetTokenAsync`, `RefreshTokenAsync`, `VerifyTokenAsync`, `RevokeTokenAsync`, `MeAsync`, `WhoAmIAsync` |
| `IUserService` | `GetAsync`, `QueryAsync`, `CreateAsync`, `UpdateAsync`, `DeleteAsync`, `BulkDeleteAsync`, `GetActiveTokensAsync`, `GetRevokedTokensAsync` |
| `IPasswordService` | `ChangePasswordAsync`, `ResetPasswordAsync`, `SetPasswordAsync` |
| `IRoleService` | CRUD, `CheckPermissionAsync`, `CheckPermissionByRoleAsync` |
| `IApplicationService`, `IWebhookService`, `IMailHookService` | CRUD |
| `IMembershipService` | `GetMembershipAsync`, `GetMembershipsAsync`, `QueryMembershipsAsync`, `CreateMembershipAsync`, `UpdateMembershipAsync`, `DeleteMembershipAsync` |
| `IActiveTokensService`, `IRevokedTokensService` | `GetAsync`, `QueryAsync` |

`IAuthenticationService` has the same name as ASP.NET Core's `Microsoft.AspNetCore.Authentication.IAuthenticationService`; use the full name or an alias if both namespaces are imported.

Every method returns an `IResponseResult` (or `IResponseResult<T>`) instead of throwing on HTTP errors:

```csharp
public class AccountController(IAuthenticationService authenticationService) : ControllerBase
{
	[HttpPost("sign-in")]
	[Unauthorized]
	public async Task<IActionResult> SignIn(SignInRequest request, CancellationToken cancellationToken)
	{
		var response = await authenticationService.GetTokenAsync(
			request.Username,
			request.Password,
			ipAddress: this.HttpContext.Connection.RemoteIpAddress?.ToString(),
			userAgent: this.Request.Headers.UserAgent,
			cancellationToken: cancellationToken);

		if (response.IsSuccess)
		{
			return this.Ok(response.Data);
		}

		return this.StatusCode((int)(response.StatusCode ?? HttpStatusCode.BadGateway), response.Message);
	}
}
```

The resource services take the token to call with as a parameter: a `BearerToken` of the signed-in user, or a `BasicToken` of your application:

```csharp
var appToken = new BasicToken($"{applicationId}:{applicationSecret}");
var users = await userService.QueryAsync(appToken, """{ "where": { "is_active": false } }""", limit: 50);
```

Wrap a raw access token with `BearerToken.CreateTemp(accessToken)`.
