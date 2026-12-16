# Lumai MCP for OpenAI Codex

Product page: [lumai.us/mcp/codex](https://lumai.us/mcp/codex)

## CLI

```bash
export LUMAI_API_KEY=YOUR_API_KEY
codex mcp add lumai --url https://lumai.us/mcp/visibility --bearer-token-env-var LUMAI_API_KEY
```

Verify: `codex mcp get lumai`

## config.toml

```toml
[mcp_servers.lumai]
url = "https://lumai.us/mcp/visibility"
bearer_token_env_var = "LUMAI_API_KEY"
```

Shared with ChatGPT Desktop MCP. Prefer a read-only key on Growth or Agency.
