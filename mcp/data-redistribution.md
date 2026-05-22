---
title: "Data redistribution guidelines"
description: "ASCN aggregates data from upstream providers, normalizes it into a single envelope, and obscures"
icon: "file-text"
---

ASCN aggregates data from upstream providers, normalizes it into a single envelope, and obscures
which upstream produced each row. These guidelines describe what customers may and may not do with
the data they receive.

## What ASCN does

- Aggregates ~30 upstream providers across 14 categories.
- Normalizes every response into the universal envelope `{data, source, cached, ts}`.
- Maps upstream vendor identity to one of 14 category labels (see [overview](./overview)).
- Fails over between upstreams when one is unavailable, transparently to the client.

## What you MAY do

You are encouraged to:

- Build AI agents, copilots, dashboards, and custom UIs that consume ASCN tool calls.
- Embed ASCN responses inside your product's own surface — chat interface, web app, mobile app.
- Transform, derive, score, rank, summarize, or visualize the data however you like.
- Cache responses within your application for the duration relevant to the data point (e.g.,
  prices for seconds, balances for minutes, on-chain history for hours).
- Build commercial products on top of ASCN — paid SaaS, paid agents, paid research products.
- Share derived insights with end users (charts, summaries, signals, alerts).

## What you MAY NOT do

Specifically prohibited:

- **Resell raw ASCN tool responses as your own API.** If your product is a thin pass-through that
  exposes our envelope under a different brand and charges for it, that is a violation.
- **Scrape ASCN systematically for bulk redistribution.** Crawling endpoints to build a parallel
  data lake for resale is prohibited. Per-request agent usage is fine; mass extraction is not.
- **Attempt to identify our upstream providers or bypass us to call them directly.** The category
  labels in `source` are deliberate; reverse-engineering them to identify upstreams and replacing
  ASCN with direct calls is a violation of our terms.
- **Use ASCN data in any way that violates an upstream provider's terms.** We pass through
  upstream constraints; redistribution of, e.g., licensed market data outside its license is your
  responsibility.

If you are unsure whether a use case fits, email <support@ascn.ai> before building.

## Service availability

ASCN is provided **as-is**. We aim for high availability but make no SLA outside enterprise
contracts. Upstream outages, rate limits, and data gaps propagate. Build retry logic and degrade
gracefully — see [errors](../getting-started/errors) for the standard `retry_after_s` hint.

Do not use ASCN as the sole data source for safety-critical, legally binding, or financially
irreversible decisions without independent verification. The category labels exist because
upstreams are swappable; treat the data as **best-effort signal**, not as a source of record.

## Licensing

- **Code** (the ASCN MCP server, the skills, the CLI): MIT licensed. Fork, modify, self-host.
- **Data** (anything returned through the MCP): provided as-is under these redistribution
  guidelines. No warranty of accuracy, completeness, or fitness for a particular purpose.

## Questions

- Commercial / enterprise questions: <sales@ascn.ai>
- Technical / general support: <support@ascn.ai>

## See also

- [Overview](./overview) — the source-obscuring model explained.
- [Pricing](../getting-started/pricing) — credit costs and plan tiers.
- [Authentication](../getting-started/authentication) — Bearer key handling.
