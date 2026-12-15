# User Manual

## Architecture

- **`backend/`** — Python 3.12+ FastAPI + Uvicorn REST & SSE API wrapping `vulnscanner`'s public library API, with Pydantic v2 models and OpenAPI generation (`backend/openapi.json`).
- **`frontend/`** — React + TypeScript + Vite + Tailwind CSS v4 single-page app using Orval-generated TanStack Query v5 hooks and React Hook Form, plus a built-in right-hand **Guide & Documentation** sidebar.
- **`docker-compose.yml`** — Runs both services bound to `127.0.0.1` with `helm` and `skopeo` preinstalled in the backend container.

---

## Running with Docker Compose

Ensure `../VulnerabilityScanner` (and `../vulnscanner-plugins` if installing plugins) is available, or configure paths in `.env` (see `.env.example`):

```sh
docker compose up --build
```

- **Web UI:** `http://127.0.0.1:3000`
- **API & Swagger UI:** `http://127.0.0.1:8000/docs`
- Host projects from `WORKSPACE_DIR` (default `..`) are mounted read-only at `/workspace`.
- Host registry credentials from `~/.docker` are mounted read-only for `skopeo` and `helm`.

---

## Local Development (Without Docker)

### Backend

```sh
python -m venv backend/.venv
backend/.venv/Scripts/python -m pip install -e ../VulnerabilityScanner
backend/.venv/Scripts/python -m pip install -e ../vulnscanner-plugins
backend/.venv/Scripts/python -m pip install -e "backend[dev]"
backend/.venv/Scripts/uvicorn vulnscanner_api.app:app --reload --host 127.0.0.1 --port 8000
```

### Frontend

```sh
cd frontend
npm install
npm run dev
```

Open `http://127.0.0.1:5173` (Vite proxies `/api` to `http://127.0.0.1:8000`).

### Regenerating OpenAPI & Frontend Hooks

After changing backend Pydantic schemas or endpoints:

```sh
backend/.venv/Scripts/python backend/scripts/export_openapi.py
cd frontend && npm run api:generate
```

---

## Using the Web Interface

### 1. Choose a Scan Target
- **Repository:** Scan a local folder (via the built-in folder picker or path) or a remote Git URL (`git_url` + optional `git_ref`). Toggle **Skip Dockerfile images** (`no_images`) when you only want lockfile/manifest findings.
- **Container Image:** Scan any registry image (`registry.example.com/app:1.2` or `@sha256:...`) or `docker:<name>`.
- **Helm Stack:** Point to a local chart directory, GitOps stage folder, or remote `oci://...` chart. Use **Inspect Stack** first to preview deployed images, missing tags, and placeholders without running a full scan.

### 2. Live Progress & Interactive Resolution
- Progress streams live over Server-Sent Events (`/api/scans/{scan_id}/events`).
- If a Helm stack has images without explicit tags or unresolved placeholders, the scan pauses in `needs_tags` / `needs_values` state and prompts you with suggested registry tags so you can resume without restarting from scratch.

### 3. Review Findings, Fix Plans & Reports
- Filter findings by severity, ecosystem, or component, and inspect `unchecked` targets so nothing is silently skipped.
- Click **Generate Fix Plan** on a repository scan to compute OSV-verified patch/minor upgrades and download `renovate.json`, `plan.md`, or `plan.json`.
- Export scan reports in **JSON**, **Markdown**, **SARIF**, or **CycloneDX** directly from the scan page.
