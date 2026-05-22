---
title: "Quickstart"
description: "Five minutes, three steps, one working tool call."
icon: "rocket"
---

Five minutes, three steps, one working tool call.

## 1. Get an API key

1. Open <https://api.ascn.ai/cabinet>.
2. Enter your email — a magic link arrives within a few seconds.
3. Click it, then **API keys → Create key**. Copy the `ascn_live_...` string.

New accounts start on the **Free** plan: 1,000 credits per month, 30 requests per minute,
up to 2 active keys. No card required.

## 2. Wire it to your client

Pick the client you use. Configuration is identical across them — only the file path changes.
Full per-client paths are in [MCP / Connecting](../mcp/connecting).

```jsonc
{
  "mcpServers": {
    "ascn-data": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://api.ascn.ai/sse",
        "--header",
        "Authorization: Bearer ascn_live_xxxxxxxxxxxxxxxx"
      ]
    }
  }
}
```

Requires Node 18+ so `npx` can fetch `mcp-remote`. Restart the client after saving.

## 3. Make a tool call

From inside your agent, run:

> What's BTC funding rate on Binance vs Hyperliquid right now? Is it extended?

The agent will call `coinglass.funding_by_exchange`, `aggregate.funding_spread`, and
`signals.funding_zscore`. Each response carries a `source` category and a `ts` timestamp.

To call ASCN without an MCP client:

```bash
curl -X POST https://api.ascn.ai/mcp/tool \
  -H "Authorization: Bearer ascn_live_xxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{"tool":"signals.funding_arbitrage","args":{"symbol":"BTC"}}'
```

```python
import httpx, asyncio

async def main():
    async with httpx.AsyncClient() as client:
        r = await client.post(
            "https://api.ascn.ai/mcp/tool",
            headers={"Authorization": "Bearer ascn_live_xxxxxxxxxxxxxxxx"},
            json={"tool": "signals.funding_arbitrage", "args": {"symbol": "BTC"}},
        )
        r.raise_for_status()
        print(r.json())

asyncio.run(main())
```

## What it cost

That three-call question burns about 10 credits: one HEAVY (`signals.funding_zscore`, 4) plus one
STANDARD (`coinglass.funding_by_exchange`, 2) plus one HEAVY (`aggregate.funding_spread`, 4).
On the Free plan you can run it roughly 100 times before refilling. Repeating the same call within
**180 seconds** costs 0 credits — see [Pricing](./pricing) for the duplicate-window rule.

## Next

- [Authentication](./authentication) — key rotation, env vars, security
- [Rate Limits](./rate-limits) — what each plan permits
- [Errors](./errors) — every error code with remediation
- [API Endpoints](../endpoints/overview) — the full tool catalog
