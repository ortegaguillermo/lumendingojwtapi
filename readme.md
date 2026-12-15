## Lumen + Dingo API + JWT Auth

A historical Lumen 5.1 example showing how Dingo API routes can require JWT authentication. Eloquent is enabled; facades are disabled.

### Local setup

1. Use an isolated development environment with PHP and Composer compatible with the checked-in `composer.lock`. The original minimum in `composer.json` is PHP 5.5.9; that does not imply support for current PHP releases or production use.
2. Run `composer install` to install the locked dependencies.
3. Configure `.env` for a disposable local database. Use your own application and JWT secrets. Treat checked-in values as examples, never as production credentials, and do not commit your local configuration changes.
4. Run `php artisan migrate` against that local database. Provision a local test user before trying to authenticate.
5. Start the development server with `php -S 127.0.0.1:8000 -t public server.php`. Keep it bound to loopback.

### Routes

| Method and path | Purpose |
| --- | --- |
| `POST /authenticate` | Public route that exchanges credentials for a JWT. |
| `GET /index` | Protected route; send the JWT in the `Authorization: Bearer <token>` header. |

These are Dingo v1 route paths. If your local Dingo configuration adds an API prefix, include it when making requests.
