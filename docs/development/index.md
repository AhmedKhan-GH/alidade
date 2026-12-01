---
kind: index
---

# Development

Development in the Alidade repository covers local preview of the static landing page, heading checks, and strict MkDocs builds.

```mermaid
flowchart LR
    site["site/"] -->|python3 -m http.server| preview["Local Site Preview"]
    docs["docs/ and mkdocs.yml"] -->|uv run and sternbild-docs| check["Heading Check"]
    check -->|mkdocs build --strict| out["build/docs-site"]
```

Local preview, validation, and build paths across the static site and documentation.

## Local Workflow and CI

Edits in `site/index.html` require no build step. Start a local HTTP server for `site/` to inspect changes in a browser.

Documentation edits in `docs/` and `mkdocs.yml` use isolated `uv` commands with Python `3.12` and `sternbild-docs` at tag `docs-v2.3.2`. The workflow in `.github/workflows/pages.yml` runs the same `sternbild-docs check-headings` check and `mkdocs build --strict` command before it deploys `_pages/` to GitHub Pages. See [Development Basics](development-basics.md) for step-by-step commands and error remedies.
