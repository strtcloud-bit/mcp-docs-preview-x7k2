---
title: "Tools"
description: "ASCN's tools — all 150 of them — are exposed over MCP via the standard tools/list and"
icon: "wrench"
---

ASCN's tools — all 150 of them — are exposed over MCP via the standard `tools/list` and
`tools/call` JSON-RPC methods. This page covers the wire-level mechanics. For the full per-tool
reference (parameters, response shape, examples), see [`../endpoints/`](../endpoints/overview).

## tools/list

Clients call `tools/list` at session start (immediately after `initialize`). ASCN returns the full
catalog — name, description, JSON-Schema for the input parameters, and an output hint:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "name": "price.get",
        "description": "Spot price for a coin in USD",
        "inputSchema": {
          "type": "object",
          "properties": { "coin_id": { "type": "string" } },
          "required": ["coin_id"]
        }
      },
      {
        "name": "signals.funding_arbitrage",
        "description": "Rank funding-rate arbs across CEX + perp DEXes",
        "inputSchema": {
          "type": "object",
          "properties": {
            "coins": { "type": "array", "items": { "type": "string" } },
            "min_spread_bps": { "type": "number" }
          }
        }
      }
    ]
  }
}
```

The catalog is static within a session. Clients should cache it.

## tools/call

A tool call wraps the tool name and arguments:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "price.get",
    "arguments": { "coin_id": "bitcoin" }
  }
}
```

ASCN responds with the universal envelope, wrapped in MCP's `content` block:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\"data\":{\"price_usd\":68421.5},\"source\":\"market\",\"cached\":false,\"ts\":\"2026-05-22T14:03:22Z\"}"
      }
    ],
    "isError": false
  }
}
```

The `text` field is a JSON-encoded string. Most clients auto-parse it.

## Errors

Tool-level errors come back with `isError: true`, and the same `error` shape from the envelope:

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\"error\":{\"code\":\"upstream_unavailable\",\"source\":\"derivatives\",\"message\":\"venue X returned 503; tried 2 fallbacks\",\"retry_after_s\":30}}"
      }
    ],
    "isError": true
  }
}
```

Protocol-level errors (bad auth, malformed JSON-RPC) come back as standard JSON-RPC `error` objects
without an envelope. Full error code catalog: [`../getting-started/errors.md`](../getting-started/errors).

## Example session

A complete three-step session:

```text
→ client: {"jsonrpc":"2.0","id":1,"method":"initialize","params":{...}}
← server: {"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2025-11-25","capabilities":{"tools":{}},"serverInfo":{"name":"ascn-data","version":"1.0.0"}}}

→ client: {"jsonrpc":"2.0","id":2,"method":"tools/list"}
← server: {"jsonrpc":"2.0","id":2,"result":{"tools":[ /* 150 tool definitions */ ]}}

→ client: {"jsonrpc":"2.0","id":3,"method":"tools/call",
           "params":{"name":"signals.funding_arbitrage","arguments":{"coins":["BTC","ETH","SOL"]}}}
← server: {"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text",
           "text":"{\"data\":{\"rows\":[...]},\"source\":\"signals\",\"cached\":false,\"ts\":\"...\"}"}],
           "isError":false}}
```

Most agent clients (Claude Desktop, Cursor, Claude Code) handle all three steps automatically when
the user types a prompt — they pick the tools, fill the arguments, and digest the envelope into
prose.

## Full reference

The per-tool docs (parameters, sample responses, credit cost, source field, common gotchas) are
organized by domain in [`../endpoints/`](../endpoints/overview):

| Domain | What's in it |
| --- | --- |
| Market & Prices | `price.get`, `price.history`, `market.coin_info`, batch prices |
| CEX & Trading | Binance / OKX / Bybit / Kraken / Bitfinex / Coinbase / KuCoin / Gate spot + perp data |
| Perp DEXes | Hyperliquid, dYdX, GMX, Drift, Vertex, Aster |
| On-chain | 8 EVM chains via explorer — balances, txs, contracts, transfers |
| DeFi & TVL | Protocol TVL, yield, fees, treasury data |
| Derivatives & Macro | Open interest, liquidations, options, ETF flows |
| Prediction Markets | Polymarket |
| Signals & Aggregators | Funding arb, basis arb, liquidation pulse, smart positioning |

## Next

- [Common MCP clients](./common-clients)
- [Data redistribution guidelines](./data-redistribution)
- [Endpoints reference](../endpoints/overview)
