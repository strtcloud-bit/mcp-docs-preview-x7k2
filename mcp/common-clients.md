---
title: "Common MCP clients"
description: "Any client that speaks the MCP 2025-11-25 protocol can talk to ASCN. Below is the curated list of"
icon: "users"
---

Any client that speaks the MCP 2025-11-25 protocol can talk to ASCN. Below is the curated list of
clients we have tested against, with one-line setup notes.

| Client | Native SSE? | Setup |
| --- | --- | --- |
| Claude Desktop | No | `mcp-remote` stdio bridge in `claude_desktop_config.json`. |
| Cursor | No | `mcp-remote` stdio bridge in `~/.cursor/mcp.json`. |
| Claude Code | Yes | `.mcp.json` in project root, or `claude mcp add --transport sse`. |
| Continue.dev | Yes | `~/.continue/config.json` with an `mcp` block. |
| LangChain MCP | Yes | `langchain-mcp-adapters` package wraps MCP tools as LangChain tools. |
| Anthropic Agent SDK | Yes | Built-in MCP client — Python and TypeScript. |
| Custom | — | Anything speaking MCP 2025-11-25 over SSE. |

---

## Claude Desktop (recommended)

Anthropic's flagship desktop client. The most polished agent UX with built-in tool drawer,
permissions, and per-server logs. Connects via `mcp-remote` because Claude Desktop currently
launches MCP servers only as stdio subprocesses.

See [Connecting → Claude Desktop](./connecting#claude-desktop).

---

## Cursor

The AI IDE. Reads `~/.cursor/mcp.json` at startup. Same `mcp-remote` bridge as Claude Desktop.
Workspace-scoped configs supported via `.cursor/mcp.json` in any repo.

See [Connecting → Cursor](./connecting#cursor).

---

## Claude Code (CLI)

Anthropic's terminal CLI. Speaks SSE natively. Project-scoped via `.mcp.json` at the repo root, or
user-scoped via `claude mcp add`.

See [Connecting → Claude Code](./connecting#claude-code).

---

## Continue.dev

Open-source AI coding assistant for VS Code and JetBrains. Native MCP support added in late 2025.
Drop into `~/.continue/config.json`:

```json
{
  "mcpServers": [
    {
      "name": "ascn-data",
      "transport": { "type": "sse", "url": "https://api.ascn.ai/sse" },
      "headers": { "Authorization": "Bearer ascn_live_xxxxxxxxxxxxxxxx" }
    }
  ]
}
```

Reload Continue's panel. Tools appear in the agent's tool list.

---

## LangChain MCP

For LangChain / LangGraph users. Install `langchain-mcp-adapters`:

```bash
pip install langchain-mcp-adapters
```

```python
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient({
    "ascn-data": {
        "transport": "sse",
        "url": "https://api.ascn.ai/sse",
        "headers": {"Authorization": "Bearer ascn_live_xxxxxxxxxxxxxxxx"},
    }
})

tools = await client.get_tools()
# pass `tools` to any LangChain agent
```

---

## Anthropic Agent SDK

The official Python and TypeScript SDKs (`claude-agent-sdk`) include an MCP client. Configure once
when constructing the agent:

```python
from claude_agent_sdk import ClaudeAgent

agent = ClaudeAgent(
    mcp_servers={
        "ascn-data": {
            "transport": "sse",
            "url": "https://api.ascn.ai/sse",
            "headers": {"Authorization": "Bearer ascn_live_xxxxxxxxxxxxxxxx"},
        }
    }
)

await agent.run("scan funding arbs on BTC, ETH, SOL right now")
```

The SDK handles `initialize`, `tools/list`, and tool-call routing automatically.

---

## Custom clients

Anything implementing the MCP 2025-11-25 protocol over SSE works:

- Endpoint: `https://api.ascn.ai/sse`
- Auth: `Authorization: Bearer <key>` header on the initial GET to `/sse`
- Protocol: MCP 2025-11-25 (JSON-RPC 2.0 over SSE)

Reference implementation of a minimal Python client: see
[`../getting-started/quickstart.md`](../getting-started/quickstart).

---

## Next

- [Data redistribution guidelines](./data-redistribution)
- [Endpoints reference](../endpoints/overview)
- [Use case guides](../guides/overview)
