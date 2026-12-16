# Lumai MCP for Claude Code

Product page: [lumai.us/mcp/claude-code](https://lumai.us/mcp/claude-code)

## Where to connect

Claude Code MCP settings (project or user config).

## Steps

1. Create a read-only Lumai key in Workspace → API & MCP.
2. Add the Lumai server to your Claude Code MCP JSON.
3. Ask Claude Code to summarise a brand’s 30-day mention rate or next steps.

## Config (`mcp.json`)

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

Prefer a read-only key in CLI agents — Lumai MCP never writes, but least privilege still helps.
