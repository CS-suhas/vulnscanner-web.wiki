# REST API Reference

Interactive OpenAPI / Swagger documentation is served at `http://127.0.0.1:8000/docs` when the backend is running.

## Endpoints

| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Health check and installed `vulnscanner` version |
| `GET` | `/api/scans` | List saved and active scans |
| `POST` | `/api/scans` | Start a new scan (`repository`, `image`, or `stack`) |
| `GET` | `/api/scans/{scan_id}` | Get scan status, summary, findings, and metadata |
| `DELETE` | `/api/scans/{scan_id}` | Delete a scan record |
| `POST` | `/api/scans/{scan_id}/cancel` | Cancel an in-progress scan |
| `GET` | `/api/scans/{scan_id}/events` | Stream live scan progress via Server-Sent Events (SSE) |
| `POST` | `/api/scans/{scan_id}/tags` | Submit missing Helm image tags to resume a `needs_tags` scan |
| `POST` | `/api/scans/{scan_id}/values` | Submit Helm placeholder values to resume a `needs_values` scan |
| `GET` | `/api/scans/{scan_id}/report/{fmt}` | Download report (`json`, `markdown`, `sarif`, `cyclonedx`) |
| `POST` | `/api/scans/{scan_id}/plan` | Start Fix Plan calculation for a completed scan |
| `GET` | `/api/scans/{scan_id}/plan` | Poll Fix Plan status and retrieve `steps` / `not_planned` |
| `POST` | `/api/scans/{scan_id}/plan/cancel` | Cancel an in-progress Fix Plan |
| `GET` | `/api/scans/{scan_id}/plan/download/{fmt}` | Download Fix Plan (`renovate`, `markdown`, `json`) |
| `POST` | `/api/inspect` | Preflight-inspect a Helm stack without scanning images |
| `POST` | `/api/stack/deployments` | Discover GitOps deployment stages for a chart/repository |
| `GET` | `/api/fs/browse` | Browse allowed workspace directories for the UI folder picker |

## Quick `curl` Examples

### Start a Repository Scan

```bash
curl -fsS -X POST http://127.0.0.1:8000/api/scans \
  -H "Content-Type: application/json" \
  -d '{
    "kind": "repository",
    "git_url": "https://github.com/my-org/my-repo.git",
    "git_ref": "main",
    "no_images": true
  }'
```

### Start a Local Path Scan (Inside Docker Compose)

```bash
curl -fsS -X POST http://127.0.0.1:8000/api/scans \
  -H "Content-Type: application/json" \
  -d '{
    "kind": "repository",
    "path": "/workspace/my-repo",
    "no_images": true
  }'
```

### Download a SARIF or CycloneDX Report

```bash
curl -fsS http://127.0.0.1:8000/api/scans/<scan_id>/report/sarif -o results.sarif
curl -fsS http://127.0.0.1:8000/api/scans/<scan_id>/report/cyclonedx -o bom.cdx.json
```

### Generate & Download a Renovate Fix Plan

```bash
curl -fsS -X POST http://127.0.0.1:8000/api/scans/<scan_id>/plan
curl -fsS http://127.0.0.1:8000/api/scans/<scan_id>/plan/download/renovate -o renovate.json
```
