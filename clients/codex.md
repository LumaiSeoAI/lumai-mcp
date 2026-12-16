# Lumai MCP for OpenAI Codex

Product page: [lumai.us/mcp/codex](https://lumai.us/mcp/codex)

## Where to connect

Codex / OpenAI agent MCP configuration.

## Steps

1. Generate a Lumai bearer key (Workspace → API & MCP).
2. Register `https://lumai.us/mcp/visibility` with the Authorization header.
3. Ask Codex to fetch competitor comparison or search stored answers.

## Config

```json
{
  "mcpServers": {
    "lumai": {
      "url": "https://lumai.us/mcp/visibility",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

## Tip

REST remains available at `/api/v1` for scripts that prefer plain HTTP over MCP tools.
