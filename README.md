# saas-pm-app-fastapi-react

A simple B2B team task board built with FastAPI (backend) and React + Vite (frontend).

- Status: WIP
- Stack: FastAPI, SQLAlchemy, Clerk (auth), React + Vite

---

## Table of contents

- Quick start
- Frontend
  - Setup
  - Run
  - Environment
  - Dependencies
- Backend
  - Setup
  - Run
  - Environment
  - Dependencies
- API examples
- Contributing
- Troubleshooting
- Useful files

---

## Quick start

1. Start backend (default port 8000)
   - Option A (helper):
     ```sh
     python backend/start.py
     ```
   - Option B (uvicorn):
     ```sh
     uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
     ```

2. Start frontend (Vite dev server, default port 5173)
   ```sh
   cd frontend
   npm ci
   npm run dev
   ```

Open the frontend at http://localhost:5173.

---

## Frontend

Location: `frontend`

Setup
```sh
# from repo root
cd frontend
# recommended Node version: use .nvmrc if present
npm ci
```

Run (dev)
```sh
npm run dev
```

Build & preview
```sh
npm run build
npm run preview
```

Environment
- Example: `frontend/.env.example` (copy to `frontend/.env` and fill)
- Main vars:
  - VITE_CLERK_PUBLISHABLE_KEY
  - VITE_API_URL (default: http://localhost:8000)

Dependencies (examples from package.json)
- @clerk/clerk-react
- react, react-dom
- react-router-dom
- vite (dev) and @vitejs/plugin-react (dev)

Notes
- Frontend communicates with backend via API helpers in `frontend/src/services/`.
- Keep `frontend/.env` out of version control; use `frontend/.env.example` for reference.

---

## Backend

Location: `backend`

Setup (venv)
```sh
cd backend
python -m venv .venv
source .venv/bin/activate   # macOS / Linux
pip install -r requirements.txt   # or `poetry install` if using Poetry
```

Run (dev)
```sh
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Or run helper:
```sh
python backend/start.py
```

Environment
- Example: `backend/.env.example` (copy to `backend/.env` and fill)
- Key vars:
  - CLERK_SECRET_KEY
  - CLERK_PUBLISHABLE_KEY
  - CLERK_JWKS_URL
  - CLERK_WEBHOOK_SECRET
  - DATABASE_URL (default: sqlite:///./taskboard.db)
  - FRONTEND_URL

Dependencies (from `pyproject.toml` / requirements)
- clerk-backend-api
- fastapi
- pyjwt
- python-dotenv
- sqlalchemy
- svix
- uvicorn

Database
- Default: SQLite. Tables are created automatically at app start (`Base.metadata.create_all(bind=engine)`).

Tests
```sh
# if tests exist
python -m pytest
```

Notes
- If import errors appear (e.g. `clerk_backend_api`), ensure the backend virtualenv is active and package installed:
  ```sh
  pip install clerk-backend-api
  # or if the package name differs:
  pip install clerk
  ```

---

## API examples (curl)

Replace `<TOKEN>` and `<TASK_ID>`.

List tasks
```sh
curl -H "Authorization: Bearer <TOKEN>" http://localhost:8000/api/tasks
```

Get task
```sh
curl -H "Authorization: Bearer <TOKEN>" http://localhost:8000/api/tasks/<TASK_ID>
```

Create task
```sh
curl -X POST -H "Authorization: Bearer <TOKEN>" -H "Content-Type: application/json" \
  -d '{"title":"New Task","description":"Details","status":"todo"}' \
  http://localhost:8000/api/tasks
```

Update task
```sh
curl -X PUT -H "Authorization: Bearer <TOKEN>" -H "Content-Type: application/json" \
  -d '{"status":"in_progress"}' \
  http://localhost:8000/api/tasks/<TASK_ID>
```

Delete task
```sh
curl -X DELETE -H "Authorization: Bearer <TOKEN>" http://localhost:8000/api/tasks/<TASK_ID>
```

Webhook (example)
```sh
curl -X POST -H "Content-Type: application/json" \
  -d '{"type":"org.created","data":{"id":"org_123"}}' \
  http://localhost:8000/api/webhooks/clerk
```

---

## Contributing

- Fork, create branch `feature/<desc>` or `fix/<desc>`.
- Add tests for new behavior.
- Run linters and tests locally.
- Open a PR with description and testing steps.
- Use `CONTRIBUTING.md` for contribution guidelines (exists).

---

## Environment examples & gitignore

- Example files: `./.env.example`, `backend/.env.example`, `frontend/.env.example`. Copy these to `.env` files locally and fill secrets.
- `.env` files should be ignored, but `.env.example` files are tracked. `.gitignore` updated to ensure `*.env.example` is not ignored.

---

## Troubleshooting

- "Import clerk_backend_api could not be resolved": activate backend venv and install `clerk-backend-api` (or `clerk`) and restart the language server.
- VS Code python import issues: ensure correct interpreter selected and restart Pyright/Pylance.

---

## Useful files

- Frontend: `frontend/src/main.jsx`, `frontend/src/services/api.js`, `frontend/src/components/`
- Backend: `backend/start.py`, `backend/app/main.py`, `backend/app/api/tasks.py`, `backend/app/api/webhooks.py`, `backend/app/core/auth.py`, `backend/app/core/clerk.py`
- Environment examples: `./.env.example`, `backend/.env.example`, `frontend/.env.example`
- Contribution: `CONTRIBUTING.md`

---

## CI (GitHub Actions)

A GitHub Actions workflow is included at `.github/workflows/ci.yml`. It runs on push and pull requests to `main` and:
- Installs backend dependencies (requirements or Poetry) and runs `pytest` if tests exist.
- Installs frontend dependencies and runs build/tests (if configured).

Add any required repository secrets (e.g., keys used by tests) in the repository Settings → Secrets.

### CI setup & notes

Follow these steps to configure CI for this repository:

1. Add repository secrets
   - Go to Settings → Secrets and variables → Actions → New repository secret.
   - Add any secrets your tests or build require (examples):
     - CLERK_SECRET_KEY
     - CLERK_PUBLISHABLE_KEY
     - CLERK_WEBHOOK_SECRET
     - SVIX_KEY
     - VITE_API_URL (if frontend build/tests need it)
   - Only add the secrets actually required by your tests or build steps.

2. Protect main (optional)
   - In Settings → Branches, add branch protection rules for `main` to require status checks (CI) on PRs.

3. Cache and performance
   - The provided workflow uses simple install steps. Consider adding dependency caching (pip/npm cache actions) if CI time becomes large.

4. Running CI locally (optional)
   - Use act (https://github.com/nektos/act) to run workflows locally:
     ```sh
     brew install act     # macOS (or follow act docs)
     act -j backend       # run backend job
     act -j frontend      # run frontend job
     ```
   - Or run the same commands manually:
     - Backend:
       ```sh
       cd backend
       python -m venv .venv
       source .venv/bin/activate
       pip install -r requirements.txt
       pytest
       ```
     - Frontend:
       ```sh
       cd frontend
       npm ci
       npm run build
       npm test --if-present
       ```

5. Troubleshooting CI failures
   - Inspect workflow logs in Actions → Workflow run.
   - If a test needs env vars, add them via Secrets or set default test values in test config.
   - For flaky front-end builds, ensure Node version in workflow matches your local dev version.

6. Add a status badge (optional)
   - Add the Actions workflow status badge to the top of the README:
     ```md
     ![CI](https://github.com/<owner>/<repo>/actions/workflows/ci.yml/badge.svg)
     ```

---

## Additional curl examples

Replace placeholders (`<TOKEN>`, `<TASK_ID>`, `<SVIX_SIGNATURE>`, etc.) with real values.

- List tasks (with token)
```sh
curl -H "Authorization: Bearer <TOKEN>" http://localhost:8000/api/tasks
```

- Create task (with assignee, due date)
```sh
curl -X POST http://localhost:8000/api/tasks \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"title":"New Task","description":"Details","status":"todo","assignee_id":"user_123","due_date":"2025-12-31"}'
```

- Update task status
```sh
curl -X PUT http://localhost:8000/api/tasks/<TASK_ID> \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"status":"in_progress"}'
```

- Delete task
```sh
curl -X DELETE http://localhost:8000/api/tasks/<TASK_ID> \
  -H "Authorization: Bearer <TOKEN>"
```

- Filter tasks (example query)
```sh
curl -H "Authorization: Bearer <TOKEN>" "http://localhost:8000/api/tasks?status=todo"
```

- Webhook test (Svix) — include Svix signature header used by your webhook verification:
```sh
curl -X POST http://localhost:8000/api/webhooks/clerk \
  -H "Content-Type: application/json" \
  -H "Svix-Signature: <SVIX_SIGNATURE>" \
  -d '{"type":"org.created","data":{"id":"org_123"}}'
```

Notes:
- For webhook development, generate Svix test signatures using your webhook secret or use Svix tooling.
- Ensure `Authorization` tokens are valid (Clerk tokens) when calling protected endpoints.

---