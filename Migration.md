## Migration

To start using ErtisAuth, you must have at least one membership and at least one user for generating tokens.
To use basic authentication method, you must have an application.
ErtisAuth incorporates a migration API endpoint to create basic resources such as membership and admin user and set administrator settings at the first installation.
The migrate command creates these resources and configures relations and settings.
The admin role will be created automatically by ErtisAuth.
The database connection string must be sent in headers to checking the database authorization.

<br/>

Request Model

```yaml
curl --location --request POST '{{base_url}}/api/v1/migrate' \
--header 'ConnectionString: {{db_connection_string}}' \
--header 'Content-Type: application/json' \
--data-raw '{
    "membership": {
        "name": "{{membership_name}}",
        "expires_in": {{token_life_time}},
        "refresh_token_expires_in": {{refresh_token_life_time}},
        "hash_algorithm": "{{hash_algorithm}}",
        "encoding": "UTF-8"
    },
    "user": {
        "username": "{{usernamme}}",
        "firstname": "{{first_name}}",
        "lastname": "{{last_name}}",
        "email_address": "{{email_address}}",
        "password": "{{password}}"
    },
    "application": {
        "name": "{{application_name}}",
        "role": "admin"
    }
}'
```

<br/>