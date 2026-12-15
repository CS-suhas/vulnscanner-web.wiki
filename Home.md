# vulnscanner-web Wiki

Welcome to the **vulnscanner-web** documentation!

**vulnscanner-web** is the browser UI and FastAPI REST/SSE API for [VulnerabilityScanner](https://github.com/CS-suhas/VulnerabilityScanner). It lets you scan local or Git repositories, container images, and Helm stacks with live streaming progress, interactively resolve missing Helm image tags and placeholders, inspect stacks before scanning, compute OSV-verified Fix Plans, and export reports in JSON, Markdown, SARIF, CycloneDX, and `renovate.json`.

## Documentation Pages

- **[User Manual](User-Manual)** — Docker Compose setup, local development, scanning workflows, interactive tag/placeholder resolution, Fix Plans, and report downloads.
- **[REST API Reference](REST-API-Reference)** — Complete list of REST and SSE endpoints with `curl` examples.
- **[Renovate Automation](Renovate-Automation)** — Headless CI integration using the REST API so Renovate opens PRs automatically.

## Related Wikis

- **[VulnerabilityScanner Wiki](https://github.com/CS-suhas/VulnerabilityScanner/wiki)** — Core CLI, `.vulnscanner.yaml`, Renovate Integration, Python API, and Security/Audit.
- **[vulnscanner-plugins Wiki](https://github.com/CS-suhas/vulnscanner-plugins/wiki)** — Built-in scanner plugins and plugin authoring guide.
