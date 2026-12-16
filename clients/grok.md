# Lumai MCP for Grok

Product page: [lumai.us/mcp/grok](https://lumai.us/mcp/grok)

## Where to connect

Grok / xAI MCP or custom tool connector (where enabled).

## Steps

1. Create a Lumai key under Workspace → API & MCP.
2. Add the MCP URL and bearer header in Grok’s tool / MCP settings.
3. Ask Grok to compare your brand against rivals for a given engine.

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

All seven Lumai MCP tools are read-only — safe to explore in chat.
