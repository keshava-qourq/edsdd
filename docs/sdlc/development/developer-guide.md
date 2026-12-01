# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `9d4f538` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
edsdd is a generated 'Library Book Lending' web app from the Quorq AI SDLC platform, split into two independently runnable apps in one repo. The frontend is an approved React 19 + Vite SPA (screens built against seeded sample data, not yet wired to the backend) using react-router-dom and an openapi-fetch client generated from the backend's OpenAPI spec. The backend is a FastAPI 0.115 service scaffolded from an approved API spec: every route except /health and the auth endpoints is a typed stub, with SQLAlchemy models, Alembic migrations, a JWT-based auth module, and a SQLite-by-default database that swaps to PostgreSQL via DATABASE_URL.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (for npm, Vite, React 19 toolchain)
- Python 3.12
- pip
- Docker and Docker Compose (for the PostgreSQL database used by backend tests and the devcontainer)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository and open it at the project root.
2. Copy .env.example to .env and fill in values as needed for your environment.
3. Backend: cd backend && pip install -r requirements.txt
4. Start a PostgreSQL database if you need one (e.g. docker compose up db from the repo root); otherwise the backend defaults to a local SQLite file (app.db).
5. Backend: run the API with uvicorn app.main:app --reload (it applies Alembic migrations and seeds users on startup).
6. Frontend: cd frontend && npm install
7. Frontend: run npm run dev to start the Vite dev server (defaults to calling the backend at http://localhost:8000).
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| backend dev server | `uvicorn app.main:app --reload` | Runs the FastAPI app from backend/, applying migrations and seeding users on startup. |
| frontend dev server | `npm run dev` | Starts the Vite dev server for the React SPA from frontend/. |
| frontend build | `npm run build` | Bundles the SPA with Vite (does not typecheck). |
| frontend preview | `npm run preview` | Serves the production build locally. |
| database | `docker compose up db` | Starts the PostgreSQL 16 container defined in docker-compose.yml, used by backend tests. |
| generate API client | `npm run gen:api` | Exports the backend's OpenAPI spec and regenerates frontend/src/api/schema.ts from it. |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `.devcontainer` | Dev container configuration for a consistent local development environment. |
| `.quorq` | Platform metadata (e.g. handoff.json) used by the Quorq AI SDLC platform. |
| `backend` | FastAPI service: app code, Alembic migrations, scripts, and tests. |
| `backend/app` | Application package: entrypoint (main.py), database setup, SQLAlchemy models, Pydantic schemas, auth, routers, and seeding. |
| `backend/alembic` | Alembic migration environment and versioned migration scripts for the schema. |
| `backend/scripts` | Utility scripts, including exporting the OpenAPI document and a smoke test. |
| `backend/tests` | Pytest suite, split into integration and unit tests. |
| `frontend` | React + Vite single-page application: approved screens, API client, and end-to-end tests. |
| `frontend/src` | Application source: API client/schema, shared lib (UI components, icons, navigation), styles, and entrypoint. |
| `frontend/e2e` | Playwright end-to-end specs and supporting fixtures (e.g. admin helpers). |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend request/response models are Pydantic 'ApiModel' subclasses that serialize to camelCase JSON (app/api_model.py), one Create/Read pair per entity.
- Backend routing is one router per architecture component that owns endpoints (backend/app/routers/), included into the FastAPI app in main.py.
- Unimplemented routes return a typed StubResponse rather than raising, so the service and its OpenAPI document stay complete while handlers are built out.
- Database schema changes go through Alembic migrations (backend/alembic/versions/), never SQLAlchemy create_all.
- Backend linting/formatting uses ruff (backend/ruff.toml); frontend uses ESLint (eslint.config.js) and Prettier (.prettierrc).
- Frontend component tests live beside the components they cover and run under Vitest with jsdom; Playwright e2e specs live separately under frontend/e2e.
- All generated screens currently read seeded sample data rather than the live backend; the typed openapi-fetch client in src/api/client.ts is the intended integration point.
- JUnit XML test reports are written to fixed reports/junit/ paths (pytest.ini, vitest and playwright configs) for the platform's dashboard.
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| backend tests | `pytest` | Runs the backend's integration/unit suite; requires a PostgreSQL database (see TESTING.md) rather than the default SQLite. |
| backend lint | `ruff check .` | Lints the backend Python code. |
| backend format check | `ruff format .` | Formats (or checks formatting of) the backend Python code. |
| frontend unit tests | `npm run test` | Runs Vitest component tests under src/. |
| frontend e2e tests | `npm run test:e2e` | Runs Playwright specs from frontend/e2e/, building/serving the app locally unless E2E_BASE_URL is set; run npm run test:e2e:install first to fetch Chromium. |
| frontend lint | `npm run lint` | Runs ESLint over the frontend app; this is the gate the platform runs during development. |
| frontend typecheck | `npm run typecheck` | Runs tsc --noEmit; not enforced by npm run build. |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| `pytest` fails against the default SQLite database. | Point DATABASE_URL at a running PostgreSQL instance (e.g. via docker compose up db) as described in TESTING.md; the backend test suite expects PostgreSQL. |
| Frontend calls to the backend are blocked by CORS. | Ensure the backend's ALLOWED_ORIGINS includes the frontend's origin; it defaults to the Vite dev server origins only. |
| Backend fails to start with an error about alembic.ini being missing. | Run the app from the backend/ directory (or the built Docker image) where alembic.ini and alembic/ sit beside app/, since migrations are required to prepare the database on startup. |
| `npm run build` succeeds but `tsc` reports type errors. | Run npm run typecheck separately; build does not typecheck, so fix reported issues before relying on a production build. |
| Playwright e2e run is slow or times out building the preview app. | A cold production build can take minutes in a sandbox; the config allows up to 300s for the preview webServer step, so allow it to finish rather than cancelling. |
<!-- sdlc:auto:end troubleshooting -->
