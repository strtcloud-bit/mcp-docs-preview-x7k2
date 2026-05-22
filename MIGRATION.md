---
title: "Documentation Migration"
description: "This page explains the relationship between the new docs/v2/ tree and the existing"
icon: "arrow-right"
---

This page explains the relationship between the new `docs/v2/` tree and the existing
documentation directories.

## What is canonical now

`docs/v2/` is the **new canonical documentation set** for ASCN. It mirrors the structure used by
mature data-API products (Nansen, Dune, CoinGecko Pro) and is the location all marketing,
developer onboarding, and API reference material will point to going forward.

Its top level is four sections:

| Section            | Purpose                                                  |
| ------------------ | -------------------------------------------------------- |
| Getting Started    | Quickstart, auth, rate limits, errors, pricing           |
| API Endpoints      | The full tool catalog, grouped by use case               |
| MCP                | Plugging ASCN into Claude, Cursor, Claude Code, etc.     |
| Guides             | End-to-end recipes for common workflows                  |

## What stays where it is

The following directories remain in place for the moment. They are **not deleted**, but they will
not receive new content — fixes flow into `docs/v2/`.

| Path                     | Status                                                  |
| ------------------------ | ------------------------------------------------------- |
| `docs/users/`            | Original customer-facing set; superseded by `docs/v2/`  |
| `docs/internal/`         | Product, GTM, and strategy notes — still authoritative  |
| `docs/skills/`           | Source-of-truth for skill `SKILL.md` files (unchanged)  |
| `docs/skills-catalog/`   | Per-skill marketing pages; will be folded into `docs/v2/guides/` over time |
| `README.md` (root)       | Developer-focused project intro; will be slimmed once `docs/v2/` is GA      |

## Why two trees exist

Splitting the cut-over avoids broken links in external referrers (skill READMEs, npm package
descriptions, marketing posts) while we move pages over. Once external referrers are updated:

1. `docs/users/` becomes a thin redirect shim — each file replaced with a one-line pointer to its
   `docs/v2/` equivalent.
2. `docs/skills-catalog/` pages are merged into `docs/v2/guides/` and the old path becomes a
   redirect.
3. `docs/internal/` remains as the team-facing companion to the public `docs/v2/` set.

Redirects will be implemented either as meta-refresh HTML files (for the rendered site) or as
filesystem symlinks (for the in-repo experience), depending on the doc host.

## What to update if you contribute

- **New developer-facing page** — write it in `docs/v2/`. Do not add to `docs/users/`.
- **Existing page in `docs/users/` needs a fix** — copy it to the equivalent slot in `docs/v2/`,
  update it there, and leave the old file untouched until the redirect pass.
- **Internal-only material** (strategy, roadmap, risks) — stays in `docs/internal/`.
- **A new skill** — keep the SKILL.md under `skills/`, write the user-facing recipe under
  `docs/v2/guides/`.

## Cross-references

- New landing: [Introduction](/introduction)
- Old landing: `docs/users/README.md` (legacy, outside this docs site)
- Internal strategy set: `docs/internal/README.md` (legacy, outside this docs site)
