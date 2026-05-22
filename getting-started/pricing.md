---
title: "Pricing"
description: "ASCN bills by credits, not by tool calls. Each endpoint is classified into one of four tiers"
icon: "dollar-sign"
---

ASCN bills by **credits**, not by tool calls. Each endpoint is classified into one of four tiers
based on its upstream cost and aggregation depth. The classification is stable across the API and
visible in the cabinet.

## Credit tiers

| Tier       | Credits | What it covers                                                                       |
| ---------- | ------- | ------------------------------------------------------------------------------------ |
| LIGHT      | 1       | Cheap, low-latency public reads — prices, tickers, market caps, sentiment, search    |
| STANDARD   | 2       | Moderate reads — token info, DeFi protocols, on-chain balances and tx, perp candles  |
| HEAVY      | 4       | Multi-source aggregations, derived signals, DEX trade data, prediction-market data   |
| GATED      | 0       | Requires user-supplied exchange key; 0 credits when auth is missing                  |

The default tier for an unmapped tool name is **STANDARD** (2 credits) — this prevents an
unmapped endpoint from under-billing.

## Plans

| Plan        | Credits / month | Rate limit       | Max active keys |
| ----------- | --------------- | ---------------- | --------------- |
| Free        | 1,000           | 30 req / min     | 2               |
| Starter     | 30,000          | 120 req / min    | 5               |
| Pro         | 300,000         | 600 req / min    | 20              |
| Enterprise  | custom          | custom           | custom          |

Plans renew monthly. Unused credits do not roll over. Top-ups are available from the cabinet at
any time and stack on top of the monthly allotment.

## The 3-minute duplicate window

Calling the same tool name **within 180 seconds** of a previous call on the same key costs
**0 credits**, regardless of arguments. This window protects agents that re-poll the same endpoint
in tight loops. It does not bypass the per-minute rate limit. See
[Rate Limits](./rate-limits#the-3-minute-duplicate-window).

## Tier examples by tool

A representative selection — the full mapping lives in
[`src/ascn_data_mcp/cabinet/pricing.py`](../../../src/ascn_data_mcp/cabinet/pricing.py).

| Tool                                  | Tier      | Credits |
| ------------------------------------- | --------- | ------- |
| `price.get`                           | LIGHT     | 1       |
| `market.trending`                     | LIGHT     | 1       |
| `exchange.funding_rate`               | LIGHT     | 1       |
| `hl.markets`                          | LIGHT     | 1       |
| `market.coin_info`                    | STANDARD  | 2       |
| `defi.protocol`                       | STANDARD  | 2       |
| `onchain.balance`                     | STANDARD  | 2       |
| `coinglass.btc_etf_flows`             | STANDARD  | 2       |
| `swap.gas_estimate`                   | STANDARD  | 2       |
| `dex.trending_pools`                  | HEAVY     | 4       |
| `prediction.markets`                  | HEAVY     | 4       |
| `aggregate.funding_spread`            | HEAVY     | 4       |
| `signals.funding_arbitrage`           | HEAVY     | 4       |
| `signals.smart_positioning`           | HEAVY     | 4       |
| `swap.compare`                        | HEAVY     | 4       |
| `exchange.balance`                    | GATED     | 0       |
| `exchange.positions`                  | GATED     | 0       |

## Worked examples

### Example 1 — Funding-arb scan

An agent answers "is BTC funding extended right now?" with three calls:

| Call                                  | Tier      | Credits |
| ------------------------------------- | --------- | ------- |
| `coinglass.funding_by_exchange`       | STANDARD  | 2       |
| `aggregate.funding_spread`            | HEAVY     | 4       |
| `signals.funding_zscore`              | HEAVY     | 4       |
| **Total**                             |           | **10**  |

On the Free plan (1,000 credits), this question runs ~100 times before refill. Repeating the
same question within 180 seconds costs 0.

### Example 2 — Wallet research

| Call                                  | Tier      | Credits |
| ------------------------------------- | --------- | ------- |
| `ens.resolve`                         | LIGHT     | 1       |
| `onchain.balance`                     | STANDARD  | 2       |
| `onchain.token_balance` x3            | STANDARD  | 6       |
| `onchain.tx`                          | STANDARD  | 2       |
| **Total**                             |           | **11**  |

### Example 3 — DEX route comparison

| Call                                  | Tier      | Credits |
| ------------------------------------- | --------- | ------- |
| `swap.compare` (fan-out across 5)     | HEAVY     | 4       |
| `swap.gas_estimate`                   | STANDARD  | 2       |
| **Total**                             |           | **6**   |

Without the aggregator, the same comparison would cost 5 separate HEAVY calls (20 credits).

## Inspecting cost programmatically

Every successful response carries a `_meta` envelope with the credits charged and the running
balance for the key:

```json
{
  "data": { "...": "..." },
  "_meta": {
    "tool": "signals.funding_arbitrage",
    "tier": "HEAVY",
    "credits_charged": 4,
    "credit_balance": 996,
    "duplicate_window": false
  }
}
```

When `duplicate_window` is `true`, `credits_charged` is 0.

## Next

- [Rate Limits](./rate-limits)
- [Errors](./errors)
- [API Endpoints](../endpoints/overview)
