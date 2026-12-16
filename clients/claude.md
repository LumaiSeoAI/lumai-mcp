# Lumai MCP for Claude

Product page: [lumai.us/mcp/claude](https://lumai.us/mcp/claude)

## Where to connect

Claude.ai custom connectors / desktop MCP settings.

## Steps

1. Open [Workspace → API & MCP](https://lumai.us) and create a **read-only** key (copy it once).
2. In Claude, add a remote MCP server with the Lumai URL and your bearer token.
3. Ask Claude things like: *“How did we do vs rivals on Perplexity this month?”*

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

Same key works for the REST API. Claude can only call the seven read-only tools.
