# Laravel Application Architecture

A starter template for Laravel projects with domain-oriented organization, versioned APIs, PostgreSQL, Redis, Docker, and GitHub Actions.

## Stack

- PHP 8.5.12 or later
- Laravel 13
- PostgreSQL 16
- Redis for queues and cache
- Nginx and PHP-FPM for local Docker development
- Pest for tests

For local development without Docker, install PHP 8.5.12 or later, Composer, Node.js, and PostgreSQL. The CI workflow runs against PostgreSQL.

## Get started with Docker

```bash
make images
docker compose up -d
make certs # optional local self-signed TLS certificate
make install
docker compose exec app php artisan migrate --seed --force
```

The application is served through Nginx on `http://localhost:8080` and `https://localhost`. `make install` installs Composer dependencies, creates `.env` from `.env.example`, and generates the application key. The default database and Redis credentials are for local development; change them for deployed environments.

Useful Make targets:

- `make up` / `make down` — start or stop the services
- `make bash` — open a shell in the PHP container
- `make artisan <command>` — run an Artisan command in the container
- `make logs` — follow service logs
- `make fix-permissions` — repair writable storage and cache directories

## Architecture

```text
app/
├── Domains/                 # Business domains / bounded contexts
│   └── User/
│       ├── Actions/
│       ├── Models/
│       └── Services/
│           ├── Contracts/
│           └── Database/
├── Http/
│   ├── Api/V1/               # Versioned API controllers and related code
│   └── Web/
└── Support/                  # Shared commands, services, HTTP helpers, traits
```

API routes are under `/api/v1`. Management routes are grouped behind Sanctum authentication; user routes are loaded separately. Shared API responses and localization middleware are configured centrally. `database/schema.dbml` provides a DBML schema source, and the development dependency `egyjs/dbml-to-laravel` provides DBML tooling.

Custom Artisan generators are registered in `app/Support/Commands`:

```bash
php artisan make:api-request User CreateUserRequest
php artisan make:api-controller User UserController --resource
php artisan make:api-resource User UserResource
php artisan make:domain-model Product Product --all
php artisan make:domain-policy Product ProductPolicy
php artisan make:domain-service Product ProductService --bind
```

Run them inside the PHP container with `make artisan <command>` when developing with Docker.

## Tests

Tests use PostgreSQL, matching CI. Start the Docker services and prepare the database, then run:

```bash
docker compose exec app php artisan test
```

The GitHub Actions CI workflow provisions PostgreSQL 16 and PHP 8.5, installs dependencies, migrates the test database, and runs the test suite. It is reusable via `workflow_call`; production deployment invokes it before deploying.

## Deployment workflows

`deploy-production.yml` and `deploy-dev.yml` are manually triggered from the GitHub Actions tab. Production runs CI first; development deploys directly. Both connect over SSH and run deployment commands on the target host. Configure these repository secrets:

- Production: `VPS_HOST`, `VPS_USER`, `VPS_SSH_PRIVATE_KEY`, `VPS_PATH`
- Development: `DEV_VPS_HOST`, `DEV_VPS_USER`, `DEV_VPS_SSH_PRIVATE_KEY`, `DEV_VPS_PATH`

Review the deployment scripts and branch names in `.github/workflows/` to match your server setup before using them.

## Troubleshooting

- If storage or bootstrap cache permissions fail, run `make fix-permissions`.
- If Docker dependencies or PHP extensions change, rebuild with `make images`.
- The app container connects to PostgreSQL at `postgres` and Redis at `redis`; host-side tools can use the published ports in `docker-compose.yml`.
