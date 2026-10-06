# ErtisAuth Documentation

ErtisAuth is a self-hosted identity and access management (IAM) server built on ASP.NET Core and MongoDB. It signs users and applications in, issues tokens, and decides what each caller is allowed to do, for any number of applications that share the same users and permissions.

This wiki is the complete guide to ErtisAuth: how it works, how to run it, and every endpoint of its REST API with request and response examples. The interactive OpenAPI reference (`/docs` on a development instance) lists the same endpoints; this wiki adds the concepts, the flows that combine several endpoints, and the rules that a schema alone can't show.

## Where to start

| If you want to... | Read |
|---|---|
| Run ErtisAuth for the first time | [Getting Started](Getting-Started) |
| Understand the building blocks | [Core Concepts](Core-Concepts) |
| Learn the conventions shared by all endpoints | [API Conventions](API-Conventions) |
| Sign users in and work with tokens | [Authentication](Authentication) |
| Control who can do what | [Authorization](Authorization) |
| Protect your own .NET APIs with ErtisAuth | [.NET SDK](SDK) |
| Run ErtisAuth in production | [Operations](Operations) |

## Guides

- [Getting Started](Getting-Started): install, configure, set up and get your first token.
- [Configuration](Configuration): every setting of the server.
- [Core Concepts](Core-Concepts): memberships, users, user types, roles, applications and more.
- [API Conventions](API-Conventions): routes, headers, pagination, queries and errors.
- [Authentication](Authentication): tokens, sign-in, refresh, verification and sign-out.
- [Authorization](Authorization): the RBAC and UBAC permission model.
- [Account Recovery and Activation](Account-Recovery): activation mails, password reset and one-time passwords.
- [Device Code Flow](Device-Code-Flow): sign in on devices without a keyboard.
- [External Identity Providers](External-Providers): Google, Apple, Facebook and Microsoft sign-in.
- [Events](Events), [Webhooks](Webhooks) and [Mail Hooks](Mail-Hooks): react to what happens in a membership.
- [.NET SDK](SDK): the client SDK and the ASP.NET Core integration.
- [Operations](Operations): health checks, metrics, logging, indexes and a production checklist.

## API reference

| Resource | Page |
|---|---|
| Setup, health check | [Getting Started](Getting-Started), [Operations](Operations) |
| Tokens | [Authentication](Authentication) |
| Active tokens, revoked tokens | [Sessions](Sessions) |
| Memberships | [Memberships](Memberships) |
| Users | [Users](Users) |
| User types | [User Types](User-Types) |
| Roles | [Roles](Roles) |
| Applications | [Applications](Applications) |
| Providers | [External Identity Providers](External-Providers) |
| Code policies, token codes | [Device Code Flow](Device-Code-Flow) |
| Events | [Events](Events) |
| Webhooks | [Webhooks](Webhooks) |
| Mail hooks | [Mail Hooks](Mail-Hooks) |
| Error codes | [Error Codes](Error-Codes) |

## License

ErtisAuth is open source under the [MIT License](https://github.com/ertugrulozcan/ErtisAuth/blob/master/LICENSE).
