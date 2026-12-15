# Renovate Automation (Headless API)

`vulnscanner-web`'s REST API can be driven headlessly from CI pipelines (without the browser UI) to scan repositories, compute OSV-verified Fix Plans, and export a `renovate.json` config so Renovate opens PRs automatically.

For the full end-to-end guide—including CLI usage, version-selection rules, NuGet handling, hosted vs. self-hosted Renovate, and Helm image snippet mode—see the **[Renovate Integration guide in the VulnerabilityScanner Wiki](https://github.com/CS-suhas/VulnerabilityScanner/wiki/Renovate-Integration)** (also available in-repo at `docs/renovate-integration.md`).

## Headless REST API Flow

1. **`POST /api/scans`** — Start a repository scan (`{"kind": "repository", "git_url": "...", "git_ref": "main", "no_images": true}`).
2. **`GET /api/scans/{scan_id}`** — Poll until `status == "done"`.
3. **`POST /api/scans/{scan_id}/plan`** — Start Fix Plan generation.
4. **`GET /api/scans/{scan_id}/plan`** — Poll until `status == "done"` and check `plan.summary.steps > 0`.
5. **`GET /api/scans/{scan_id}/plan/download/renovate`** — Save the response as `renovate.json`.
6. **Run Renovate** with `requireConfig: "ignored"` and the downloaded plan injected into `repositories`:

```bash
jq -n --arg repo "my-org/my-repo" --slurpfile plan renovate.json '{
  platform: "github",
  onboarding: false,
  requireConfig: "ignored",
  repositories: [
    ($plan[0] + { repository: $repo })
  ]
}' > renovate-run-config.json

docker run --rm \
  -e RENOVATE_TOKEN="${GITHUB_TOKEN}" \
  -v "$(pwd)/renovate-run-config.json:/usr/src/app/config.json:ro" \
  renovate/renovate:latest
```
