# Lumai MCP for Cursor

Product page: [lumai.us/mcp/cursor](https://lumai.us/mcp/cursor)

## Settings

Settings → MCP → Add new global MCP server (or edit the JSON file).

1. Create a read-only Lumai key (Workspace → API & MCP, Growth or Agency).
2. `export LUMAI_API_KEY=your_key` in your shell profile, then **fully restart Cursor**.
3. Merge into `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project).

```json
{
  "mcpServers": {
    "lumai": {
      "url": "https://lumai.us/mcp/visibility",
      "headers": {
        "Authorization": "Bearer ${env:LUMAI_API_KEY}"
      }
    }
  }
}
```

Cursor expands `${env:NAME}`. Remote servers do **not** support `envFile`.

Ready-made: [`configs/cursor-mcp.json`](../configs/cursor-mcp.json)
