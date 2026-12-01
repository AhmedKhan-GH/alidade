---
kind: index
---

# Introduction

Alidade is the intensive learning platform from Sternbild. The landing page presents Alidade as a learning harness with adaptive depth. The site describes Alidade as "Learn any subject, at any depth. Lessons adapt to your understanding in real time."

## Sternbild Workflow

Alidade pairs with Astrolabe inside the Sternbild application suite. The landing page shows this two-stage sequence in `section#flow`. A user studies a field in Alidade (`Learn`), and then does specialized work at speed in Astrolabe (`Work`).

```mermaid
flowchart LR
    alidade["Alidade (Learn)"] -->|study domain| astrolabe["Astrolabe (Work)"]
```

Companion workflow from Alidade to Astrolabe on the landing page.

## Repository Status

Packaged application downloads for Alidade are in preparation. The hero section shows a disabled button (`Download · in preparation`), and the product header shows a disabled `Download` action.

At present, this repository publishes two static outputs through GitHub Pages. The root path serves the landing page from `site/`, and `/docs/` serves the documentation site from `docs/`.

## Documentation Map

The table maps each section of the Alidade documentation.

| Section | Scope |
|---|---|
| [Background](background.md) | Upstream inspiration, repository licenses, and code separation. |
| [Architecture](architecture/index.md) | Repository layout, shared Sternbild assets, and the GitHub Pages pipeline. |
| [Development Basics](development/development-basics.md) | Requirements, local preview, heading checks, and strict MkDocs builds. |
