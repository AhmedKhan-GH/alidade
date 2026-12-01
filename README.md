# Alidade

Alidade is the intensive learning platform and learning harness from Sternbild. The landing page defines the product as "Learn any subject, at any depth. Lessons adapt to your understanding in real time."

Packaged application downloads are in preparation. This repository publishes the static landing page and the MkDocs documentation through GitHub Pages.

## Repository Layout

The table lists the primary files and folders in this repository.

| Path | Purpose |
|---|---|
| `site/` | Static landing page (`index.html`) and social preview image (`assets/og.png`). |
| `docs/` | Source files and navigation manifests for product documentation. |
| `mkdocs.yml` | Build configuration for MkDocs Material and `sternbild-docs`. |
| `.github/workflows/pages.yml` | Workflow that builds and publishes the landing page and `/docs/` on GitHub Pages. |

## Documentation

Product documentation lives in [`docs/`](docs/index.md). Check the documentation headings and build the strict static site with `uv`:

```bash
uv run --no-project --python 3.12 \
  --with "git+https://github.com/AhmedKhan-GH/organization@docs-v2.5.0#subdirectory=packages/sternbild-docs" \
  sternbild-docs check-headings

uv run --no-project --python 3.12 \
  --with mkdocs==1.6.1 \
  --with mkdocs-material==9.8.1 \
  --with mkdocs-awesome-nav==3.3.0 \
  --with pymdown-extensions==13.1 \
  --with "git+https://github.com/AhmedKhan-GH/organization@docs-v2.5.0#subdirectory=packages/sternbild-docs" \
  mkdocs build --strict -d build/docs-site
```

## Background

Alidade takes inspiration from [`amosblomqvist/learnharness`](https://github.com/amosblomqvist/learnharness) (`AGPL-3.0`), alongside [`amosblomqvist/learn`](https://github.com/amosblomqvist/learn) (no license). Alidade is an independent Sternbild product and contains no code, text, or configuration from either upstream repository. See [Background](docs/background.md) for details.
