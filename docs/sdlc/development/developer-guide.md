# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `0a68f89` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
Water Remainder is a Quorq-generated two-app repository: a Vite + React 19 single-page frontend containing the fully approved, reviewed UI screens running on seeded sample data, and a FastAPI 0.115 backend that currently only exposes a health check plus a generated sign-in/auth router (no product architecture had been approved yet, so backend routes beyond auth and /health are stubs). The backend persists through SQLAlchemy models with Alembic migrations, defaulting to a local SQLite file for easy local startup while PostgreSQL 16 (via docker-compose) is the approved production/test database. The frontend talks to the backend through a generated openapi-fetch client (src/api/client.ts, regenerated with npm run gen:api) and stores its session token in localStorage.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (for npm/Vite/React 19 toolchain)
- Python 3.12 (matches backend/Dockerfile base image)
- pip
- Docker and Docker Compose (for the PostgreSQL 16 service in docker-compose.yml)
- PostgreSQL 16 (required for running backend pytest, per TESTING.md; not needed for a bare dev run which defaults to SQLite)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository and copy the environment template: cp .env.example .env
2. Backend: cd backend && pip install -r requirements.txt
3. (Optional, for Postgres-backed dev/test) from the repo root: docker compose up -d db
4. Backend: start the API with uvicorn app.main:app --reload (it runs Alembic migrations and seeds users on startup; defaults to sqlite:///./app.db unless DATABASE_URL is set)
5. Frontend: cd frontend && npm install
6. Frontend: npm run dev to start the Vite dev server against the running backend
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| backend dev | `uvicorn app.main:app --reload` | Runs the FastAPI app from backend/, applying migrations and seeding users on startup via its lifespan handler |
| frontend dev | `npm run dev` | Starts the Vite dev server for the React SPA |
| frontend build | `npm run build` | Bundles the app with Vite (does not typecheck) |
| frontend preview | `npm run preview` | Serves the production build locally |
| db up | `docker compose up -d db` | Starts the PostgreSQL 16 container defined in docker-compose.yml |
| regen api client | `npm run gen:api` | From frontend/: exports the backend's OpenAPI schema and regenerates src/api/schema.ts |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `frontend/` | Vite + React 19 SPA: approved screens running on seeded sample data |
| `frontend/src` | App source: blocks (UI components), api client/schema, lib (api/session/ui helpers), entry point |
| `frontend/e2e` | Playwright acceptance tests, run with npm run test:e2e |
| `backend/` | FastAPI service: app code, Alembic migrations, tests, Dockerfile |
| `backend/app` | Application package: main.py entrypoint, models, schemas, auth router, database session setup, seed logic |
| `backend/app/routers` | Per-component routers for generated API endpoints |
| `backend/alembic` | Alembic migration environment and versioned migration scripts |
| `backend/tests` | Pytest unit and integration tests, plus shared fixtures (conftest.py) |
| `backend/scripts` | Utility scripts: OpenAPI export and a smoke test |
| `.devcontainer/` | Devcontainer configuration for a consistent dev environment |
| `.quorq/` | Platform handoff metadata for the generated project |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend Pydantic models all extend ApiModel (app/api_model.py) so JSON fields are camelCase
- One SQLAlchemy model class per approved data entity (app/models.py)
- One FastAPI router per architecture component that owns endpoints (app/routers/)
- Unimplemented routes return a typed StubResponse placeholder rather than failing, keeping the OpenAPI document complete
- Database schema is managed only through Alembic migrations, never SQLAlchemy create_all
- Backend session is request-scoped via the get_db dependency, one SQLAlchemy Session per request
- Frontend never calls fetch directly; all API calls go through the generated client in src/api/client.ts, regenerated with npm run gen:api
- Frontend component tests live beside the components they cover and only match src/**/*.{test,spec}.{ts,tsx}
- Playwright e2e specs live under e2e/ beside src/, separate from Vitest's scope
- Test runs write JUnit XML to a fixed reports/junit/ folder (pytest, Vitest, Playwright) for platform reporting
- CORS origins are controlled via the ALLOWED_ORIGINS env var, falling back to the local Vite dev origins
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| backend tests | `pytest` | Runs unit and integration tests from backend/ (requires PostgreSQL per TESTING.md); writes JUnit XML to reports/junit/pytest.xml |
| backend lint | `ruff check .` | Lints the backend codebase |
| backend format | `ruff format .` | Formats the backend codebase |
| frontend unit tests | `npm test` | Runs Vitest component tests with coverage/JUnit reporting |
| frontend lint | `npm run lint` | Runs ESLint across the frontend app (gate during development) |
| frontend e2e | `npm run test:e2e` | Runs Playwright acceptance tests; builds/serves the app and boots the backend locally unless E2E_BASE_URL is set |
| frontend e2e browser install | `npm run test:e2e:install` | Installs the Chromium browser Playwright needs |
| frontend typecheck | `npm run typecheck` | Runs tsc --noEmit (not run by npm run build) |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| pytest fails with ModuleNotFoundError: No module named 'app' | Run pytest from the backend/ directory so pytest.ini's pythonpath = . setting applies |
| Backend fails to start with an error about alembic.ini being missing | Ensure alembic.ini and the alembic/ directory sit beside app/ (as the Dockerfile copies them); don't run the app from a partial checkout |
| Frontend requests are blocked by CORS | Set the ALLOWED_ORIGINS env var (comma separated) on the backend to include the frontend's origin, or rely on the localhost:5173 default during local dev |
| Backend pytest suite needs a real database | Start PostgreSQL with docker compose up -d db and point DATABASE_URL at it, per TESTING.md |
| Playwright e2e run can't reach a backend | Either set E2E_BASE_URL to a deployed URL, or ensure backend/.venv exists with dependencies installed so playwright.config.ts's local webServer command can boot it |
<!-- sdlc:auto:end troubleshooting -->
