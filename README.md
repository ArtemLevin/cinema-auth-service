# Cinema Auth Service
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.1x-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Stack-DC382D?logo=redis&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-migrations-4B8BBE)
![OpenTelemetry](https://img.shields.io/badge/Tracing-OpenTelemetry-blueviolet)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Pre-commit](https://img.shields.io/badge/Code%20Style-pre--commit-brightgreen)
![Mypy](https://img.shields.io/badge/mypy-Strict-important)
![Tests](https://img.shields.io/badge/tests-pytest-informational)

Production-ready authentication and RBAC service for an online cinema platform, built with **FastAPI**. It provides JWT-based auth (access/refresh), Yandex OAuth, TOTP **MFA**, role & permission management, login history with **partitioned** tables, rate limiting backed by **Redis**, and **OpenTelemetry** tracing with **Jaeger**.

> Interactive docs: `http://localhost:8000/api/v1/docs` (after Docker start)

---

## Table of Contents
- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Layout](#project-layout)
- [Quick Start (Docker)](#quick-start-docker)
- [Configuration](#configuration)
- [Database Migrations & Partitioning](#database-migrations--partitioning)
- [API Overview](#api-overview)
- [OAuth (Yandex)](#oauth-yandex)
- [MFA (TOTP)](#mfa-totp)
- [Rate Limiting](#rate-limiting)
- [Tracing & Observability](#tracing--observability)
- [CLI Utilities](#cli-utilities)
- [Testing](#testing)
- [Development](#development)
- [Troubleshooting](#troubleshooting)
- [Changelog](#changelog)
- [Contributing](#contributing)
- [License](#license)

## Features
- **AuthN & AuthZ**: Registration, login, refresh, logout; role-based permissions, assign/revoke roles.
- **Sessions hygiene**: *Log out all other sessions* endpoint.
- **MFA**: TOTP setup/verification flow ready for integration.
- **3rd‑party login**: Yandex OAuth with redirect/callback.
- **Audit trail**: User login history stored in PostgreSQL; **range‑partitioned** by `login_at` for scalability.
- **Resilience**: Redis-backed token blacklists & rate limiting (leaky bucket).
- **Observability**: OpenTelemetry traces for FastAPI/SQLAlchemy/Redis/HTTPX, export to **Jaeger**.
- **DevX**: Strict typing (mypy), `pre-commit` linters, ready-to-run **Docker Compose** stack.
- **Healthcheck & CORS**: `/health` endpoint and permissive CORS by default (tune in prod).

## Architecture
```
        ┌──────────────┐        JWT/Session        ┌─────────────┐
Client ─┤  FastAPI     ├──────────────────────────▶│  Redis      │
        │  (app.main)  │◀── rate limits / cache ──┤  (Stack)    │
        └─────┬────────┘                           └─────────────┘
              │  SQLAlchemy (Async)   Traces
              ▼                              ┌─────────────────────┐
        ┌──────────────┐ Alembic Migrations │ OpenTelemetry (OTLP)│
        │ PostgreSQL   │◀──────────────────▶│ Jaeger UI :16686     │
        └──────────────┘                    └─────────────────────┘
```
- Services defined in `auth_service/docker-compose.yml`: **auth-service**, **db**, **redis**, **jaeger**.
- App entrypoint runs DB migrations before starting Uvicorn.

## Tech Stack
- **Language**: Python 3.12
- **Web**: FastAPI, Starlette Sessions, CORS
- **DB**: PostgreSQL 15, SQLAlchemy 2.x, Alembic
- **Cache/Queue**: Redis Stack
- **Security**: `python-jose` (JWT), `passlib` (bcrypt), `pyotp` (TOTP), `itsdangerous`
- **OAuth**: `authlib` (Yandex)
- **Tooling**: pytest, mypy, ruff, bandit, detect-secrets, pre-commit
- **Obs**: OpenTelemetry, Jaeger
- **Runtime**: Docker, Docker Compose

## Project Layout
```
artemlevin-auth_sprint_1/
└── auth_service/
    ├── app/
    │   ├── api/v1/routes/        # auth & roles endpoints
    │   ├── core/                 # security, logging, OAuth, tracing
    │   ├── db/                   # session management
    │   ├── models/               # SQLAlchemy models
    │   ├── schemas/              # Pydantic v2 schemas
    │   ├── services/             # auth & role services
    │   └── utils/                # cache, rate limiter
    ├── alembic/                  # migrations (incl. partitioning DDL)
    ├── docker-compose.yml
    ├── Dockerfile
    ├── entrypoint.sh             # run migrations, then start Uvicorn
    ├── requirements.txt
    └── .env.exm                  # sample env file
```

## Quick Start (Docker)
> Requires **Docker** and **Docker Compose**.

```bash
# 1) Go to the service folder
cd auth_service

# 2) Create and edit your env file (name is intentionally .env.exm -> .env)
cp .env.exm .env
# open .env and adjust DB/Redis/JWT/Frontend/Yandex settings

# 3) Build & start all services
docker compose up -d --build

# 4) Verify services are healthy
docker compose ps
# API: http://localhost:8000/health
# Docs: http://localhost:8000/api/v1/docs
# Jaeger UI: http://localhost:16686
# Postgres (host): 5433  -> container 5432
```

**Regenerate initial migration (optional)**  
If you change models and need a new migration:
```bash
docker compose run --rm --entrypoint bash auth-service -c \
  "alembic -c /app/alembic.ini revision --autogenerate -m 'Create initial tables'"
docker compose down && docker compose up -d
```

## Configuration
All settings come from `.env` (loaded by pydantic-settings). Important keys:

| Key | Example | Description |
|-----|---------|-------------|
| `DATABASE_URL` | `postgresql+asyncpg://auth_user:auth_pass@db:5432/auth_db` | Main DB (async) |
| `TEST_DATABASE_URL` | `postgresql+asyncpg://test_user:test_password@db:5432/test_auth_db` | Test DB (async) |
| `JWT_SECRET_KEY` | long-random-string | Access-token secret (>=16 chars) |
| `JWT_REFRESH_SECRET_KEY` | long-random-string | Refresh-token secret (>=16 chars) |
| `JWT_ALGORITHM` | `HS256` | JWT algorithm |
| `REDIS_URL` | `redis://redis:6379` | Redis Stack URL |
| `FRONTEND_URL` | `http://localhost:3000` | SPA callback URL |
| `SESSION_SECRET_KEY` | long-random-string | Starlette SessionMiddleware secret |
| `YANDEX_CLIENT_ID` | `...` | OAuth client id |
| `YANDEX_CLIENT_SECRET` | `...` | OAuth secret |
| `YANDEX_CALLBACK_URL` | `http://localhost:8000/api/v1/auth/yandex/callback` | OAuth callback |

> Note: app defaults enable permissive CORS (`*`). Tighten for production.

## Database Migrations & Partitioning
On startup, the container runs:
```bash
alembic -c /app/alembic.ini upgrade head
```
Login history is **range‑partitioned** by `login_at`. To (re)generate the partitioning migration:
```bash
docker compose run --rm --entrypoint bash auth-service -c \
  "alembic -c /app/alembic.ini revision --autogenerate -m 'Partition login_history by login_at'"
# then open the generated revision and paste DDL from alembic/create_login_history_partitions.py
docker compose build auth-service
docker compose up -d db redis
docker compose run --rm --entrypoint bash auth-service -c \
  "alembic -c /app/alembic.ini upgrade head"
docker compose up -d auth-service
```

## API Overview
Base path: `/api/v1`  
Auth:
- `POST /auth/register` — create user
- `POST /auth/login` — exchange login/password for access+refresh JWT
- `POST /auth/refresh` — refresh token pair
- `POST /auth/logout` — invalidate current refresh token
- `POST /auth/logout_all_other_sessions` — keep this session, invalidate others
- `GET  /auth/history?limit&offset` — current user’s login history
- `GET  /auth/yandex/login` — redirect to Yandex OAuth
- `GET  /auth/yandex/callback` — OAuth callback (redirects to `FRONTEND_URL` with tokens)

Roles (requires `manage_roles` or superuser):
- `POST   /roles/` — create role
- `GET    /roles/` — list roles
- `GET    /roles/{role_id}` — get by id
- `PUT    /roles/{role_id}` — update
- `DELETE /roles/{role_id}` — delete
- `POST   /roles/{role_id}/assign/{user_id}` — assign role to user
- `DELETE /roles/{role_id}/revoke/{user_id}` — revoke role from user
- `GET    /roles/{user_id}/permissions` — resolve effective permissions

OpenAPI/Swagger UI available at **`/api/v1/docs`**.

## OAuth (Yandex)
- `GET /auth/yandex/login` starts the OAuth flow.
- After successful authorization, the service performs **login‑or‑register** and redirects to `FRONTEND_URL` with tokens in the query string.

## MFA (TOTP)
The service exposes schemas and service logic for TOTP-based MFA (via `pyotp`) to be integrated in your UI flow (setup QR, verify code, mark session `mfa_verified`).

## Rate Limiting
A Redis **leaky bucket** limiter enforces request quotas by traffic type (`default`, `login`, `register`) and **role‑based** capacities/TTL, configurable through `Settings.rate_limit_config`. 429 responses return a structured error payload.

## Tracing & Observability
- **OpenTelemetry** auto‑instruments FastAPI, SQLAlchemy, Redis, and HTTPX.
- Export via OTLP (HTTP) to **Jaeger** (already in `docker-compose.yml`).
- Jaeger UI at `http://localhost:16686`.

## CLI Utilities
Create a superuser inside the container:
```bash
docker compose run --rm --entrypoint bash auth-service -c \
  "python -m app.cli create-superuser"
```

## Testing
Run tests (ensure `TEST_DATABASE_URL` exists):
```bash
docker compose run --rm --entrypoint bash auth-service -c "pytest -q"
```

## Development
Local (no Docker):
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r auth_service/requirements.txt
export $(cat auth_service/.env | xargs)   # or use direnv
alembic -c auth_service/alembic.ini upgrade head
uvicorn app.main:app --reload --port 8000 --app-dir auth_service
```
Quality gates:
```bash
pre-commit install
pre-commit run --all-files
mypy auth_service
pytest -q
```

## Troubleshooting
- **DB not ready**: the entrypoint waits for Postgres/Redis; check `docker compose logs db redis`.
- **Migration issues**: ensure the `alembic` volume is mounted and versions are created.
- **CORS/Session**: adjust `FRONTEND_URL`, `SESSION_SECRET_KEY`, and allowed origins.

## Changelog
See [`Changelog.md`](../Changelog.md).

## Contributing
PRs are welcome! Please run linters and tests before submitting.

## License
**TBD** — add a license that fits your policy (MIT/Apache-2.0/BSD-3-Clause).

---

<sub>Generated from the project source to reflect current endpoints, settings, and Docker topology.</sub>
