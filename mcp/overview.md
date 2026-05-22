---
title: "Overview"
description: "The Model Context Protocol (MCP) is an open protocol shipped by Anthropic in November 2024 for"
icon: "plug"
---

## What MCP is

The Model Context Protocol (MCP) is an open protocol shipped by Anthropic in November 2024 for
connecting AI clients to external tool servers. It defines a small JSON-RPC vocabulary —
`initialize`, `tools/list`, `tools/call`, plus resource and prompt extensions — and standardizes
transports (stdio for local processes, SSE for remote servers). Any MCP-aware client speaks to any
MCP-compliant server without per-integration code.

## Why ASCN ships an MCP

Crypto agents historically have to juggle 8+ separate API integrations — one for prices, one for
on-chain, one for funding, one for prediction markets, one for DEX aggregation, and so on. Each
brings its own auth, rate limit, response shape, and billing line. ASCN collapses that:

| What you'd otherwise wire up | What ASCN gives you |
| --- | --- |
| 8 API keys, rotated independently | One Bearer key |
| 8 billing dashboards | One credit ledger |
| 8 different JSON response shapes | One envelope: `{data, source, cached, ts}` |
| 8 client libraries to update | One MCP connection |
| Manual cross-venue aggregation | Pre-aggregated signals (funding arb, basis, liquidation pulse) |

## The connection model

ASCN supports both MCP transports:

| Transport | When to use | Endpoint |
| --- | --- | --- |
| SSE (Server-Sent Events) | Production. Long-lived, server-pushed, the default for hosted MCPs. | `https://api.ascn.ai/sse` |
| stdio | Local development against a self-hosted ASCN. | `python -m ascn_data_mcp.server` |

Remote MCP clients that only speak stdio (Claude Desktop currently) bridge to SSE via the
`mcp-remote` npx package. The bridge runs locally as a stdio subprocess and proxies to our SSE
endpoint. See [Connecting](./connecting).

## Authentication

Every request carries a Bearer key in the `Authorization` header:

```
Authorization: Bearer ascn_live_xxxxxxxxxxxxxxxx
```

Test keys start `ascn_test_`. Live keys start `ascn_live_`. Keys are generated in the cabinet at
<https://api.ascn.ai/cabinet>. The header is passed through `mcp-remote --header` for stdio
bridges, or set in the client's SSE config directly for native SSE clients.

## Response envelope

Every successful tool call returns the same envelope:

```json
{
  "data": { /* tool-specific payload */ },
  "source": "exchange",
  "cached": false,
  "ts": "2026-05-22T14:03:22Z"
}
```

| Field | Meaning |
| --- | --- |
| `data` | The tool-specific payload — quotes, balances, ranked rows, whatever the tool returns. |
| `source` | One of 14 category labels (see below). Never the upstream vendor name. |
| `cached` | `true` if the response came from our 3-minute window cache (free re-fetch). |
| `ts` | ISO 8601 UTC timestamp of the data point, not the response time. |

Errors use a parallel shape:

```json
{
  "error": {
    "code": "upstream_unavailable",
    "source": "derivatives",
    "message": "venue X returned 503; tried 2 fallbacks",
    "retry_after_s": 30
  }
}
```

Full error code reference: [`../getting-started/errors.md`](../getting-started/errors).

## Source obscuring

The `source` field is one of 14 category labels — never the upstream vendor name. The categories:

```
market         exchange      defi          onchain       derivatives
prediction     signals       aggregate     dex           perpdex
swap           sentiment     search        oracle
```

Why we do this:

- **Upstream is an implementation detail.** We swap providers behind the scenes for capacity, cost,
  or coverage. Your agent should not depend on a specific vendor's quirks.
- **Single envelope.** No client-side branching on which vendor returned what.
- **Resilience.** When an upstream goes down, we fail over inside the same category; the agent
  sees no change in response shape.

This is a deliberate product choice. If you need direct upstream attribution, you are looking for a
different kind of service — see [data redistribution guidelines](./data-redistribution).

## Next

- [Connecting to ASCN](./connecting) — get a client wired up.
- [Tools](./tools) — how `tools/list` and `tools/call` work over the wire.
- [Endpoints reference](../endpoints/overview) — the full 150-tool catalog.
