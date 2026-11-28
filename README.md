# SLADeck

SLADeck is a local multi-tenant SaaS MVP for support and operations teams. It manages service requests, SLAs, assignments, comments, immutable audit events, automated escalation notifications and operational analytics.

**Stack:** Python · FastAPI · PostgreSQL · Redis · Celery · Next.js · TypeScript · Docker

**Review links:** [Architecture](docs/architecture.md) · [Deployment considerations](docs/deployment.md) · [CI runs](https://github.com/marcellabongiolo/SLADeck/actions)

## Problem and engineering decisions

Support teams need to track service requests, response deadlines and resolution deadlines while keeping each organization's data isolated. SLADeck models this workflow as a local, reproducible portfolio application.

| Engineering area | Implementation |
|---|---|
| API and authorization | FastAPI, access/refresh tokens and organization-scoped RBAC |
| Persistence | PostgreSQL and Alembic migrations |
| Background processing | Redis, Celery Worker and Beat for deadline checks |
| Reliability | Idempotent SLA notifications and audit events |
| Frontend | Next.js and TypeScript request and workspace workflows |
| Verification | Backend integration tests, 90% coverage gate and Chromium regression tests with mocked API responses |

**Reviewer walkthrough:** Start the Docker stack, create an account and workspace, configure an SLA policy, create a request, assign it and inspect its activity timeline and operational analytics. See the main workflow below for the full sequence.

**Scope:** local portfolio MVP; no public deployment or production-scale validation is claimed.

## Architecture

```
Next.js + TypeScript
        |
        v
     FastAPI
        |
        v
   PostgreSQL <---- Celery worker
        ^              ^
        |              |
        +---------- Redis
                       ^
                       |
                  Celery Beat
```

The Docker Compose stack includes PostgreSQL, Redis, a migration job, FastAPI, Celery Worker, Celery Beat and the Next.js frontend.

## Implemented capabilities

- authentication with access/refresh tokens;
- organization-scoped RBAC and tenant isolation;
- request inbox with search and status/priority filters;
- SLA policies and first-response/resolution deadlines;
- request assignment and lifecycle controls;
- comments and request activity timeline;
- immutable audit events;
- idempotent SLA warning/breach notifications;
- in-app notification center;
- operational analytics for workload and SLA health;
- PostgreSQL migrations;
- automated backend tests and coverage gate;
- frontend typecheck and production build;
- Docker Compose local stack;
- GitHub Actions validation for backend, frontend and container builds.

## Quickstart with Docker

Prerequisites: Docker with Compose support.

1. Create a local environment file:

```bash
cp .env.example .env
```

2. Set a non-default `SLADECK_JWT_SECRET` in `.env`.

3. Start the complete stack:

```bash
docker compose up --build
```

4. Open:

- Frontend: http://localhost:3000
- API: http://localhost:8000
- OpenAPI: http://localhost:8000/docs

The migration container applies the current Alembic schema before the API and worker services start.

To stop the stack:

```bash
docker compose down
```

To remove the local PostgreSQL volume as well:

```bash
docker compose down -v
```

## Local development

### Backend

```bash
cd backend
python -m pip install -e ".[dev]"
alembic upgrade head
uvicorn sladeck.api:app --reload
```

Set `SLADECK_DATABASE_URL` and `SLADECK_REDIS_URL` when PostgreSQL and Redis are not running on their defaults.

Run quality checks:

```bash
ruff check .
pytest -q --cov=sladeck --cov-report=term-missing
```

The backend coverage configuration requires at least 90%.

### Frontend

```bash
cd frontend
npm ci
npm run typecheck
npm run build
npm run dev
```

For the frontend to call a non-default API, set `NEXT_PUBLIC_API_URL` before building. Next.js embeds this public URL in the browser bundle; changing only the runtime environment does not update a built frontend.

Compose reads `.env` at the repository root and passes this URL as a frontend build argument. It also uses `SLADECK_CORS_ORIGINS` for the API. For development without Docker, configure the frontend in `frontend/.env.local` and the backend in `backend/.env` (or export variables in their respective terminals). See [deployment preparation](docs/deployment.md).

## Main workflow

1. Register or sign in.
2. Create/select an organization.
3. Create an SLA policy.
4. Create a request.
5. Assign and update the request.
6. Record first response and comments.
7. Worker/Beat checks SLA deadlines.
8. Notifications and audit events are persisted.
9. Analytics show workload and SLA health.

## Security and tenant isolation

Business data is constrained by organization membership. Cross-tenant access is covered by integration tests, including request and activity access. Request, policy and membership relationships also enforce organization ownership at the database/API boundary.

Secrets are provided through environment variables. Production configuration rejects the default development JWT secret.

## CI

GitHub Actions validates:

- Python 3.12 and 3.13;
- Ruff;
- PostgreSQL/Redis-backed pytest suite;
- 90% backend coverage gate;
- frontend TypeScript checks;
- frontend production build;
- Docker Compose configuration;
- backend and frontend container builds.

## Known limitations

- This is an MVP, not a production deployment platform.
- There is no external email/SMS notification provider.
- Analytics are intentionally focused on operational request/SLA metrics.
- The Compose configuration is designed for reproducible local/demo environments rather than high availability.
- The frontend currently uses a browser-side API client and local session storage rather than a dedicated BFF.
- No cloud deployment manifests are included.

## Architecture documentation

See [docs/architecture.md](docs/architecture.md) for the domain model, tenant isolation, SLA engine, background processing and API boundaries.


## First workspace setup

Open the frontend home page and choose **Create account**, or **Sign in** for an existing account. A new account can create a workspace, create its first SLA policy (response and resolution deadlines in minutes), then create requests using that policy. Policy creation is authorized by the backend for owners, admins and managers.

The frontend validates the access token with `/auth/me` before loading the workspace. Tokens remain in browser local storage for this local MVP; an expired session requires signing in again.

### Browser regression tests

From `frontend/`, run `npm ci`, `npm run build`, `npx playwright install chromium`, then `npm run test:e2e`. Chromium tests cover onboarding, a missing-session redirect, invalid credentials and sign-out. These frontend tests intercept API responses; the PostgreSQL-backed backend suite separately checks authorization and business behavior. CI runs both suites.
