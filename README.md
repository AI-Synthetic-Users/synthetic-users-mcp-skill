# Synthetic Users MCP skill

Connect Claude (Desktop, Code, claude.ai) or any MCP-compatible client to
[Synthetic Users](https://syntheticusers.io) — an agent skill for the hosted
remote MCP server that queues LLM-powered synthetic-user UX tests against a
URL and returns real failure reports, no local install required.

## Install

```bash
npx skills add AI-Synthetic-Users/synthetic-users-mcp-skill -a claude-code
```

Or for any [skills.sh](https://skills.sh)-compatible agent (Cursor, GitHub
Copilot, Gemini CLI):

```bash
npx skills add AI-Synthetic-Users/synthetic-users-mcp-skill -a cursor
```

This installs [`skills/synthetic-users-mcp/SKILL.md`](skills/synthetic-users-mcp/SKILL.md),
which walks the agent through connecting to `https://api.syntheticusers.io/mcp`.

## What it does

The server exposes standard MCP tools to queue a synthetic-user test run
against any URL, pick a persona and a task to evaluate, and read back the
resulting UX report — directly from a chat with your AI assistant.

Auth is standards-based OAuth 2.1 + PKCE: point your client at the URL, log in
once in your browser, click Approve, done. No API key required for
interactive use (a static API key remains available for CI/non-interactive
clients — see the skill for details).

## Manual install (no `skills` CLI)

Skip the CLI and just add the server directly — see
[`skills/synthetic-users-mcp/SKILL.md`](skills/synthetic-users-mcp/SKILL.md)
for exact config snippets per client.

## License

MIT — see [LICENSE](LICENSE).
