---
title: "Rate Limits"
description: "ASCN enforces two independent limits: a per-minute request rate and a monthly credit"
icon: "gauge"
---

ASCN enforces two independent limits: a **per-minute request rate** and a **monthly credit
allotment**. Both reset on a rolling basis. Hitting either returns a structured error
(see [Errors](./errors)).

## Plan matrix

| Plan        | Credits / month | Rate limit       | Max active keys |
| ----------- | --------------- | ---------------- | --------------- |
| Free        | 1,000           | 30 req / min     | 2               |
| Starter     | 30,000          | 120 req / min    | 5               |
| Pro         | 300,000         | 600 req / min    | 20              |
| Enterprise  | custom          | custom           | custom          |

Per-key ceilings can be configured below the plan default from the cabinet — useful for capping
a dev key.

## How the rate limit is measured

- The window is a 60-second sliding bucket, evaluated per **key** (not per IP, not per user).
- Requests that exceed the limit return `429 rate_limited` with a `Retry-After` header in seconds.
- SSE connection handshakes count as one request. Tool calls over an open SSE session each count.

## Credit allotment

Credits are debited at tool-call time, after a successful response. See [Pricing](./pricing)
for the LIGHT (1) / STANDARD (2) / HEAVY (4) / GATED (0) breakdown.

When the balance hits zero the next call returns `402 insufficient_credits`. Top up or upgrade
from the cabinet — credits are added immediately.

## The 3-minute duplicate window

Calling the **same tool name** with **any arguments** within **180 seconds** of a previous call on
the same key costs **0 credits**. This is enforced via an idempotency bucket on
`(key_id, tool_name, ts // 180)`.

This is intentional: agents often re-poll the same endpoint in tight loops. The window protects
both the user (no surprise credit burn) and ASCN (upstreams stay cached). It does **not** bypass
the rate limit — duplicate calls still consume the 60-second request budget.

Example: an agent polls `signals.funding_arbitrage` four times in a minute. The first call costs
4 credits; calls 2 through 4 cost 0. All four count against the per-minute rate limit.

## Tactics for staying under

- **Use signal endpoints**. One `signals.funding_arbitrage` call replaces a fan-out of ten and
  costs 4 credits flat.
- **Batch where possible**. `price.batch` accepts a list of ids in one call.
- **Cache on the client**. Even within the 3-minute free window, returning a cached value beats
  paying the request-limit cost.
- **Separate keys per workflow**. A noisy backtest does not have to compete with your prod agent.

## Enterprise

For sustained > 600 req/min or > 300k credits/month, contact <sales@ascn.ai>. Enterprise tiers
support dedicated rate-limit pools, custom IP allowlists, and SLAs.

## Next

- [Errors](./errors) — including `rate_limited` and `insufficient_credits`
- [Pricing](./pricing) — credit costs per tool
