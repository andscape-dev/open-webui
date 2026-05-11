# AGENTS.md

## Project overview

Open WebUI — a self-hosted AI chat frontend (SvelteKit 5 + FastAPI). Two-codebase monorepo: frontend in repo root, backend under `backend/`.

This is a personal fork of [Open WebUI](https://github.com/open-webui/open-webui) for personal patches and upstream contributions.

## Architecture

- **Frontend**: SvelteKit 5 with Svelte 5, static adapter (SPA mode). Builds into `build/` which the backend serves.
  - `src/lib/components/` — Svelte components
  - `src/lib/apis/` — generated API client wrappers
  - `src/routes/` — SvelteKit file-based routing (grouped under `(app)/`)
- **Backend**: FastAPI app at `backend/open_webui/main.py:app`. Uvicorn entrypoint: `open_webui:app`.
  - `backend/open_webui/routers/` — API route modules (30 routers)
  - `backend/open_webui/models/` — SQLAlchemy models + data access layer
  - `backend/open_webui/internal/db.py` — DB engine/session setup
  - `backend/open_webui/retrieval/` — RAG: loaders, embedding, vector DB adapters (14 backends in `retrieval/vector/dbs/`)
  - `backend/open_webui/utils/` — shared utilities (auth, middleware, MCP, OAuth, etc.)
  - `backend/open_webui/socket/` — Socket.IO real-time layer
  - `backend/open_webui/config.py` — all app config, runs Alembic migrations on startup
  - `backend/open_webui/env.py` — environment loading, paths, device detection
  - `backend/open_webui/migrations/` — Alembic migrations (auto-run on startup)
  - `backend/open_webui/internal/migrations/` — legacy Peewee migrations (pre-Alembic)

## Commands

### Frontend
```
npm run dev            # dev server (runs pyodide fetch first, then vite)
npm run build          # production build (runs pyodide fetch first)
npm run check          # svelte-check (type checking)
npm run lint:frontend  # eslint with --fix
npm run format         # prettier
npm run test:frontend  # vitest
```

### Backend
```
cd backend && bash dev.sh                # run backend dev server on :8080 with --reload
ruff format backend/                     # format Python
ruff check --fix backend/                # lint Python
pylint backend/                          # full lint (npm run lint:backend)
```

### Full lint (both)
```
npm run lint   # runs lint:frontend → lint:types → lint:backend sequentially
```

### Docker
```
docker compose up -d            # full stack (Ollama + Open WebUI) on :3000
docker compose up -d --build    # rebuild and start
```

## Dev setup

Run frontend and backend separately:
1. `npm install` (root)
2. `npm run dev` — starts Vite on :5173
3. In a separate terminal: `cd backend && bash dev.sh` — starts FastAPI on :8080
4. Frontend proxies API calls to backend via CORS (dev.sh sets `CORS_ALLOW_ORIGIN`)

Environment config lives in `.env` at repo root (see `.env.example`). Key vars: `OLLAMA_BASE_URL`, `OPENAI_API_BASE_URL`, `OPENAI_API_KEY`.

## Style conventions

- **Frontend**: Prettier — tabs, single quotes, no trailing commas, 100 char width (`.prettierrc`)
- **Backend**: Ruff — single quotes, 120 char line length, `google` docstyle convention (`pyproject.toml`)
- **Pre-commit**: runs `ruff --fix backend` and `ruff-format backend` only (`.pre-commit-config.yaml`)
- **Svelte**: suppresses `css-unused-selector` warnings (`svelte.config.js`)

## Testing

- Frontend unit tests: `npm run test:frontend` (vitest, `--passWithNoTests`)
- E2E tests: Cypress (`cypress/`), expects app on `localhost:8080`
- Backend tests: `backend/open_webui/test/` — requires running services (Redis, DB); no simple `pytest` command in CI
- CI: most lint/test workflows are `.disabled`; active CI runs are `format-backend.yaml` (ruff format check) and `format-build-frontend.yaml` (format + build + vitest)

## Database

- SQLAlchemy async with Alembic migrations (auto-applied on startup via `config.py`)
- Supports SQLite (default), PostgreSQL (`psycopg`), MySQL, and SQLCipher
- Legacy Peewee migrations in `internal/migrations/` (pre-Alembic history)
- Vector DB is configurable: Chroma (default), Qdrant, Milvus, Pinecone, Weaviate, PGVector, OpenSearch, Elasticsearch, Oracle, MariaDB, S3Vector, OpenGauss

## Build & package

- `npm run build` produces static SPA in `build/` (adapter-static with `fallback: index.html`)
- The Python package (`pyproject.toml`) bundles the built frontend into the wheel via `force-include`
- Hatch build system; version is read from `package.json`
- Python: `>=3.11, <3.13`; Node: `>=18.13.0, <=22.x.x`

## Gotchas

- `npm run dev` and `npm run build` both run `scripts/prepare-pyodide.js` first — don't skip it
- SvelteKit uses static adapter (not Node adapter) — the backend serves the built SPA directly
- Backend `env.py` auto-loads `.env` from repo root using `dotenv`
- `backend/open_webui/` is the Python package root; `backend/` is the source directory (Hatch `sources = ["backend"]`)
- Console logs are stripped in non-dev builds (`vite.config.ts` esbuild `pure`)
- Vitest has no separate config file — uses `vite.config.ts`
