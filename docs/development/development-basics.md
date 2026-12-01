---
kind: procedure
---

# Development Basics

Preview the landing page locally, check documentation headings, serve the documentation site, and run a strict static build.

```mermaid
sequenceDiagram
    participant D as Developer
    participant S as HTTP Server
    participant M as uv and MkDocs
    D->>S: python3 -m http.server 8000 --directory site
    S-->>D: landing page on 127.0.0.1:8000
    D->>M: sternbild-docs check-headings
    M-->>D: 0 headings break the title rule
    D->>M: mkdocs serve or mkdocs build --strict
    M-->>D: build/docs-site ready
```

Local preview and verification sequence for the landing page and documentation.

## Requirements

The table lists the tools required for local preview and documentation builds.

| Requirement | Detail |
|---|---|
| Python | Version `>= 3.12` for local HTTP preview and MkDocs builds |
| `uv` | `uv run --no-project` runner for pinned documentation packages |

## Steps

### Landing Page Preview

1. Start a local static server from the repository root.

    ```bash
    python3 -m http.server 8000 --directory site
    ```

    Open `http://127.0.0.1:8000/` in a browser to inspect `site/index.html`.

### Documentation Checks and Build

1. Check every Markdown heading under `docs/` against the Title Case rule.

    ```bash
    uv run --no-project --python 3.12 \
      --with "git+https://github.com/AhmedKhan-GH/organization@docs-v2.3.2#subdirectory=packages/sternbild-docs" \
      sternbild-docs check-headings
    ```

    ```text
    0 of N docs headings break the title rule
    ```

2. Serve the documentation site locally for live edits.

    ```bash
    uv run --no-project --python 3.12 \
      --with mkdocs==1.6.1 \
      --with mkdocs-material==9.8.1 \
      --with mkdocs-awesome-nav==3.3.0 \
      --with pymdown-extensions==13.1 \
      --with "git+https://github.com/AhmedKhan-GH/organization@docs-v2.3.2#subdirectory=packages/sternbild-docs" \
      mkdocs serve
    ```

3. Build the static documentation site in strict mode.

    ```bash
    uv run --no-project --python 3.12 \
      --with mkdocs==1.6.1 \
      --with mkdocs-material==9.8.1 \
      --with mkdocs-awesome-nav==3.3.0 \
      --with pymdown-extensions==13.1 \
      --with "git+https://github.com/AhmedKhan-GH/organization@docs-v2.3.2#subdirectory=packages/sternbild-docs" \
      mkdocs build --strict -d build/docs-site
    ```

`mkdocs.yml` sets `validation.anchors: warn`. Thus `--strict` fails on any broken internal link or absent heading anchor.

## Result

The local server displays `site/index.html` at `http://127.0.0.1:8000/`. Zero documentation headings fail `sternbild-docs check-headings`. `mkdocs build --strict -d build/docs-site` exits with code `0` and writes the static site to `build/docs-site`.

## Errors

| Symptom | Cause | Remedy |
|---|---|---|
| Port `8000` is already in use | Another local process binds port `8000` | Pass another port number to `python3 -m http.server` |
| Heading check exits `1` | A heading breaks Title Case, article, or punctuation rules | Rewrite the heading as a noun phrase in Title Case without articles or colons |
| Strict MkDocs build fails on anchor warning | An internal link targets an absent page or anchor | Fix the target path or anchor in Markdown and rerun `mkdocs build --strict -d build/docs-site` |
| `uv: command not found` | `uv` is not on `PATH` | Install `uv` and repeat the documentation command |
| Network error on `git+https://github.com/...` | No network access to fetch `sternbild-docs` | Check network connectivity and repeat the `uv run` command |
