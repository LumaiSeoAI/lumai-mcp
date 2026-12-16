# Lumai MCP for ChatGPT

Product page: [lumai.us/mcp/chatgpt](https://lumai.us/mcp/chatgpt)

## ChatGPT web (plugins)

Plugins → + → **Add custom MCP server**.

OpenAI’s UI supports **OAuth**, **No authentication**, or mixed — **not** a static `Authorization: Bearer` key.

Lumai requires a workspace API key today, so the web connector **cannot finish auth** until Lumai ships MCP OAuth. Use Codex / Desktop below, or Claude / Cursor / Claude Code.

## ChatGPT Desktop / Codex (Bearer works)

Shared config: `~/.codex/config.toml`.

```bash
export LUMAI_API_KEY=YOUR_API_KEY
codex mcp add lumai --url https://lumai.us/mcp/visibility --bearer-token-env-var LUMAI_API_KEY
```

Or hand-edit:

```toml
[mcp_servers.lumai]
url = "https://lumai.us/mcp/visibility"
bearer_token_env_var = "LUMAI_API_KEY"
```

Plans: **Growth** or **Agency**. Prefer a read-only key.
