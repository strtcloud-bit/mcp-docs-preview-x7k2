---
title: "Errors"
description: "ASCN returns structured errors as JSON envelopes. Every error has a stable code string that"
icon: "octagon-alert"
---

ASCN returns structured errors as JSON envelopes. Every error has a stable `code` string that
your agent can branch on. HTTP status follows REST conventions; the `code` is the source of
truth for programmatic handling.

```json
{
  "error": {
    "code": "insufficient_credits",
    "message": "plan 'free' is out of credits — refill or upgrade",
    "retry_after_s": null
  }
}
```

## Authentication errors

| Code                    | HTTP | When it fires                                      | What to do                                                |
| ----------------------- | ---- | -------------------------------------------------- | --------------------------------------------------------- |
| `no_auth`               | 401  | No `Authorization` header on the request           | Add `Authorization: Bearer ascn_live_...`                 |
| `bad_auth`              | 401  | Header does not match the form `Bearer <token>`    | Check for typos, missing `Bearer ` prefix, extra spaces   |
| `invalid_key`           | 401  | Token unknown to the cabinet, or revoked           | Verify the key in the cabinet, rotate if needed           |
| `insufficient_credits`  | 402  | Key is valid but monthly credit balance is 0       | Top up or upgrade at <https://api.ascn.ai/cabinet>        |
| `auth_missing`          | 200  | Gated tool called without a user exchange key      | Configure exchange auth, or do not call gated tools       |

`auth_missing` is the only auth-shaped error that does not consume credits and returns 200 — it is
explicitly an "I cannot do this for you yet" rather than a transport failure. The envelope is:

```json
{ "error": "auth_missing", "tool": "exchange.balance" }
```

## Rate and quota errors

| Code                   | HTTP | When it fires                                            | What to do                                              |
| ---------------------- | ---- | -------------------------------------------------------- | ------------------------------------------------------- |
| `rate_limited`         | 429  | You exceeded your plan's per-minute request budget       | Honor `Retry-After`, slow down, or upgrade              |
| `insufficient_credits` | 402  | Monthly credit allotment exhausted                       | Top up or upgrade                                        |

Both errors include a `retry_after_s` field where applicable. `rate_limited` always populates it;
`insufficient_credits` leaves it null because the answer is "buy more credits", not "wait".

## Upstream errors

These come from the data provider behind a tool. ASCN normalizes them and applies a circuit
breaker per upstream so one unhealthy vendor does not take down your whole agent loop.

| Code                   | HTTP | When it fires                                                       | What to do                                                |
| ---------------------- | ---- | ------------------------------------------------------------------- | --------------------------------------------------------- |
| `upstream_rate_limit`  | 429  | The provider rate-limited us after retries                          | Honor `retry_after_s`, then try again                     |
| `upstream_unavailable` | 502  | Network error, 5xx after retries, or DNS failure                    | Retry with backoff; if persistent check status page       |
| `circuit_open`         | 503  | The breaker for this upstream is open due to recent failures        | Wait — breaker auto-recovers; pick a different tool       |
| `bad_request`          | 400  | Upstream rejected the request (bad params, unknown symbol, etc.)    | Validate `args` against the [endpoint reference](../endpoints/overview) |

## Validation errors

| Code             | HTTP | When it fires                                       | What to do                                                |
| ---------------- | ---- | --------------------------------------------------- | --------------------------------------------------------- |
| `unknown_tool`   | 404  | The `tool` field does not match any registered tool | Check spelling against [endpoints](../endpoints/overview)|
| `bad_args`       | 400  | Required argument missing or wrong type             | Compare to the tool schema                                |

## Handling errors in code

```python
import httpx, asyncio

async def call(tool, args, key):
    async with httpx.AsyncClient() as client:
        r = await client.post(
            "https://api.ascn.ai/mcp/tool",
            headers={"Authorization": f"Bearer {key}"},
            json={"tool": tool, "args": args},
        )
        data = r.json()
        if "error" in data:
            err = data["error"]
            code = err["code"] if isinstance(err, dict) else err
            if code == "rate_limited":
                await asyncio.sleep(err.get("retry_after_s", 1))
                return await call(tool, args, key)
            if code in ("upstream_unavailable", "circuit_open"):
                await asyncio.sleep(2)
                return await call(tool, args, key)
            raise RuntimeError(f"{code}: {err.get('message', '')}")
        return data
```

```bash
curl -s -X POST https://api.ascn.ai/mcp/tool \
  -H "Authorization: Bearer ascn_live_xxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{"tool":"price.get","args":{"id":"bitcoin"}}' \
  | jq '.error // .'
```

## Next

- [Authentication](./authentication)
- [Rate Limits](./rate-limits)
- [Pricing](./pricing)
