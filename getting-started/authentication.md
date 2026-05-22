---
title: "Authentication"
description: "ASCN uses Bearer API keys issued from the cabinet. There are no client secrets, no OAuth flows,"
icon: "shield-check"
---

ASCN uses **Bearer API keys** issued from the cabinet. There are no client secrets, no OAuth flows,
no signed requests — one header on every call.

## Issuing a key

1. Sign in via magic link at <https://api.ascn.ai/cabinet>.
2. Open **API keys → Create key**.
3. Copy the `ascn_live_...` token. It is shown once; the cabinet stores only a hash.

Each plan caps the number of simultaneously active keys (Free: 2, Starter: 5, Pro: 20, Enterprise:
custom). Revoke unused keys from the same page.

## Sending the header

Every request — SSE handshake, MCP tool call, REST endpoint — uses the same header:

```
Authorization: Bearer ascn_live_xxxxxxxxxxxxxxxx
```

```bash
curl -N https://api.ascn.ai/sse \
  -H "Authorization: Bearer ascn_live_xxxxxxxxxxxxxxxx"
```

```python
import httpx

headers = {"Authorization": f"Bearer {API_KEY}"}
async with httpx.AsyncClient(headers=headers) as client:
    r = await client.post(
        "https://api.ascn.ai/mcp/tool",
        json={"tool": "price.get", "args": {"id": "bitcoin"}},
    )
    print(r.json())
```

The server validates the key on every request: missing, malformed, unknown, or unfunded keys
return a structured error (see [Errors](./errors)).

## Magic-link login

The cabinet itself has no password. To sign in:

1. Enter your email.
2. We send a single-use link that expires in 15 minutes.
3. Clicking it sets a session cookie scoped to the cabinet only — it does **not** authenticate
   API calls. Only the bearer key does that.

If you lose access to the email address, contact <support@ascn.ai>.

## Rotating a key

Keys do not expire automatically. Rotate when:

- The token is exposed in a log, screenshot, or repo.
- An engineer leaves the team.
- You suspect abuse (sudden credit burn, requests from unknown IPs).

To rotate:

1. **Create key** in the cabinet — copy the new token.
2. Roll your client config or env var.
3. After confirming the new key works, **Revoke** the old one. Revocation is immediate; in-flight
   SSE connections drop within one heartbeat.

## Environment variable convention

Recommended layout:

```bash
# ~/.ascn.env  (chmod 600)
ASCN_API_KEY=ascn_live_xxxxxxxxxxxxxxxx
```

```python
import os, httpx

API_KEY = os.environ["ASCN_API_KEY"]
client = httpx.AsyncClient(headers={"Authorization": f"Bearer {API_KEY}"})
```

For MCP clients, embed the bearer directly in the per-client config file
(see [MCP / Connecting](../mcp/connecting)). MCP runners do not currently expand env vars
inside the config — paste the literal token.

## Gated tools (exchange auth)

A small set of tools require **your own** exchange API key — they hit your CEX account, not ours.
These are marked **GATED** in [Pricing](./pricing) and currently include
`exchange.balance` and `exchange.positions`. When no exchange key is configured these tools
return `{"error": "auth_missing"}` and **do not consume credits**.

Configure exchange keys per-key in the cabinet under **Exchange Connections**.

## Security notes

- The token is the entire credential — anyone holding it can spend your credits. Treat it like a
  password.
- Never paste a live key into a public repo, issue tracker, or screenshot. The cabinet only stores
  a hash; if a key leaks we cannot recover it for you — rotate.
- Prefer separate keys per environment (dev / staging / prod) so a leak has a small blast radius.
- All ASCN endpoints are TLS-only. Plain HTTP is rejected.
- The cabinet supports **per-key rate limit ceilings** below your plan default — useful for
  pinning a dev key to a low ceiling.

## Next

- [Rate Limits](./rate-limits)
- [Errors](./errors)
- [Pricing](./pricing)
