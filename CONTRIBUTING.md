# Contributing to the ASCN docs

This directory is a [Mintlify](https://mintlify.com/docs) docs site. The full config lives in `docs.json`.

## Run locally

```bash
npm i -g mintlify
cd docs/v2
mintlify dev
```

Mintlify opens a preview at `http://localhost:3000` and live-reloads as you edit.

Requirements: Node 18+. If `mintlify dev` complains about a missing dependency, run `npm i -g mintlify` again to pick up the latest CLI.

## Add a new page

1. Create the file under `docs/v2/`. Use `.mdx` if you want Mintlify components, `.md` for plain markdown.
2. Add YAML frontmatter at the top:

   ```yaml
   ---
   title: "Page Title"
   description: "Short SEO/social description, one line."
   icon: "lucide-icon-name"
   ---
   ```

   Lucide icon catalog: <https://lucide.dev/icons>.

3. Register the page in `docs.json` under the appropriate `navigation.tabs.groups.pages` array. The entry is the path relative to `docs/v2/` without the extension (e.g. `"endpoints/01-market-and-prices/price.get"`).
4. Internal links should use the same slug-only form: `[Quickstart](/getting-started/quickstart)` — no `.md` extension.

## Use Mintlify components

The most useful components in this docs set:

| Component | When to use |
| --- | --- |
| `<CardGroup>` + `<Card>` | Landing-page nav, capability summaries. |
| `<Steps>` + `<Step>` | Sequential recipes, setup walkthroughs. |
| `<CodeGroup>` | Multiple languages for the same call (curl + Python). |
| `<Tabs>` + `<Tab>` | Same instructions across different clients/OSes. |
| `<AccordionGroup>` + `<Accordion>` | Collapsible FAQ or error references. |
| `<ParamField>` | API parameters with type/required/default. |
| `<ResponseField>` | API response fields. |
| `<Note>` / `<Warning>` / `<Tip>` | Inline callouts. |

Full component reference: <https://mintlify.com/docs/components>.

## Style conventions

- Dark mode is the default (set in `docs.json`).
- Emerald `#10b981` is the brand primary.
- No body emoji — frontmatter `icon` uses Lucide names.
- Bundle curl + Python in a single `<CodeGroup>`.
- Source-obscured language: refer to upstreams by category (`market`, `exchange`, `derivatives`, ...) — never by upstream vendor name in user-facing copy.

## Deploy

See `DEPLOY.md` for hosted-vs-self-host paths.
