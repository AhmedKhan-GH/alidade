---
kind: index
---

# Architecture

The Alidade repository combines a static product site and a MkDocs documentation site into one GitHub Pages artifact. Shared components, brand marks, and fonts come from the central Sternbild repository.

```mermaid
flowchart LR
    site["site/"] --> assemble["Assemble _pages/"]
    docs["docs/ and mkdocs.yml"] --> check["sternbild-docs check-headings"]
    check --> build["mkdocs build --strict"]
    build -->|build/docs-site| assemble
    org["organization/shared/* and organization/assets/*"] -.->|runtime assets| deploy["GitHub Pages (/alidade/ and /alidade/docs/)"]
    assemble -->|upload artifact| deploy
```

Build and deployment flow from repository sources and central Sternbild assets to GitHub Pages.

## Repository Layout

The table lists the tracked files and directories in the Alidade repository.

| Path | Role |
|---|---|
| `.github/workflows/pages.yml` | GitHub Actions workflow that validates docs, builds MkDocs, and deploys `_pages/`. |
| `.gitignore` | Ignores local editor state, `node_modules/`, `/build/`, and `/_pages/`. |
| `README.md` | Repository summary, layout overview, build commands, and upstream background. |
| `mkdocs.yml` | Configuration for MkDocs Material, `awesome-nav`, and `sternbild-docs`. |
| `site/index.html` | Static landing page for Alidade. |
| `site/assets/og.png` | Preview image for Open Graph links. |
| `docs/` | Markdown documentation pages and `.nav.yml` navigation manifests. |

## Landing Page Design

`site/index.html` renders the public product page without a build step. Two scripts from `organization/shared/` register the `<sternbild-bar variant="product">` top bar and the sticky `<sternbild-product-header>` bar. The product header displays the Alidade icon, the `Docs` link (`docs/`), and a disabled `Download` action.

Typography and brand marks load from `organization/assets/`. `@font-face` rules load `AlidadeDisplay-Regular.woff2` for Alidade wordmarks, `AstrolabeDisplay-Regular.woff2` for the Astrolabe wordmark, `SternbildDisplay-Regular.woff2` as display fallback, and `IBMPlexSansCondensed-Regular.ttf` for text. The product header uses `font="alidade"`, and the page loads `alidade-icon-minerals.svg`, `astrolabe-icon-minerals.svg`, and `sternbild-lockup.svg`.

The hero section (`header.hero#top`) places an inline SVG aura behind the centered product lockup. Five light beams rise from one horizon point at `0`, `18`, and `36` degrees from vertical, with a horizon line and two hairline arcs. Below the title and description, `.actions` pairs a disabled download button (`Download · in preparation`) with a `Docs` link.

Below the hero, `section#flow` presents a two-card workflow diagram. The first card highlights Alidade (`Learn`), a bronze arrow connects both cards, and the second card links to Astrolabe (`Work`). The footer pairs the central `sternbild-lockup.svg` mark with a link to `sternbild.org` and the site links.

## Documentation and GitHub Pages Pipeline

The documentation site uses MkDocs Material with `awesome-nav` and the `sternbild` plugin from `sternbild-docs` at tag `docs-v2.3.4`. `mkdocs.yml` sets `site_url` to `https://ahmedkhan-gh.github.io/alidade/docs/`, enables `validation.anchors: warn`, and selects `product_font: alidade`. It also sets `extra.homepage: contents/`, and the header logo then opens the tree in `docs/contents.md`. The `sternbild` plugin supplies the slate theme, bundled fonts, and `assets/brand/alidade-icon-minerals.svg`.

The workflow in `.github/workflows/pages.yml` runs on manual dispatch and on pushes to `main` that modify `site/**`, `docs/**`, `mkdocs.yml`, or the workflow file. It installs the pinned Python `3.12` packages, runs `sternbild-docs check-headings`, and builds `build/docs-site` with `mkdocs build --strict`. Then the workflow copies `site/.` into `_pages/` and copies `build/docs-site` into `_pages/docs`. GitHub Pages then deploys `_pages/` to publish the landing page at `/alidade/` and the documentation at `/alidade/docs/`.
