---
name: synthetic-users-mcp
description: Connect Claude (Desktop, Code, claude.ai) or any MCP-compatible client to Synthetic Users, so an agent can queue synthetic-user UX tests against a URL and read back failure reports. Use when setting up the Synthetic Users remote MCP server, running a synthetic user test from an AI assistant, or troubleshooting Synthetic Users OAuth/API-key auth for MCP.
---

# Synthetic Users MCP Server

Synthetic Users runs LLM-powered synthetic users against a product URL in a real
browser and returns UX failure reports. This skill connects any MCP-compatible
client to the hosted remote server at `https://api.syntheticusers.io/mcp` — no
local install, no API key required for interactive clients.

## Prerequisites

A free Synthetic Users account. Sign up at
[app.syntheticusers.io](https://app.syntheticusers.io) — no credit card, no
setup step beyond logging in once during the connection flow below.

## Quick install (OAuth — recommended)

The server implements the standard MCP authorization flow (OAuth 2.1 + PKCE,
dynamic client registration). Point your client at the URL; on first use it
opens your browser, you log in and click **Approve**, and the client handles
the rest — no key to copy anywhere.

### Claude Code

```bash
claude mcp add --transport http synthetic-users https://api.syntheticusers.io/mcp
```

### Claude Desktop, Cursor, Windsurf, VS Code, or any MCP-compatible client

Add to your client's MCP config (e.g. `claude_desktop_config.json`,
`.cursor/mcp.json`, `.vscode/mcp.json`):

```json
{
  "mcpServers": {
    "synthetic-users": {
      "url": "https://api.syntheticusers.io/mcp"
    }
  }
}
```

Reconnect the server if your client shows an auth error — that's the client
rediscovering the login flow, not a broken connection.

## Non-interactive / CI (API key)

For agents, scripts, or clients that don't support the browser-based OAuth
flow, mint an API key at
[app.syntheticusers.io/settings/api-keys](https://app.syntheticusers.io/settings/api-keys)
and send it as a Bearer header:

```json
{
  "mcpServers": {
    "synthetic-users": {
      "url": "https://api.syntheticusers.io/mcp",
      "headers": {
        "Authorization": "Bearer sk_live_YOUR_KEY"
      }
    }
  }
}
```

(Client config key for custom headers varies — Claude Code uses
`--header "Authorization: Bearer sk_live_..."` on `claude mcp add`.)

## Available tools

| Tool | Description |
|---|---|
| `list_personas` | List library and caller-owned personas available for runs. |
| `add_allowed_target` | Add a host pattern you consent to test (required before testing a new host). |
| `start_site_test` | Queue a synthetic-user run against a public URL — pick a persona and a task/flow to evaluate. |
| `get_test_status` | Fetch run status and session metadata. |
| `get_report` | Fetch a session or aggregate failure report (markdown or JSON). |
| `get_ux_map` | Fetch the run-derived UX map built from the observed browser transcript. |

## Example usage

Once connected, ask your assistant things like:

- "Add example.com as an allowed target, then run a synthetic user test on it as a skeptical first-time buyer."
- "What's the status of my last Synthetic Users run?"
- "Get the aggregate report for run `run_...` and summarize the top 3 failures."

## Troubleshooting

**"Authorization required" / repeated login prompts** — remove and re-add the
server in your client. Some clients cache a stale client registration; a fresh
add clears it.

**Using an API key and still getting 401** — API keys are separate from OAuth
tokens; make sure the header is exactly `Authorization: Bearer sk_live_...`
(or `sk_test_...` in a non-production environment) with no extra whitespace.

**"missing_persona" error from `start_site_test`** — pass `persona_ids`,
`persona_id`, or an inline `persona` object; the tool needs to know who is
testing the flow.

## Security model

- OAuth 2.1 with mandatory PKCE (S256) and dynamic client registration — no
  shared secrets, no client-side API key handling for interactive use.
- OAuth access tokens are scoped to the MCP endpoint only — they cannot mint
  API keys or reach account-management endpoints, even if a client is
  compromised.
- Legacy static API keys keep working unchanged for non-interactive use.
- Testing a target requires an explicit `add_allowed_target` consent step —
  the server never tests a host you haven't authorized.
