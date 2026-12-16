# Lumai MCP for Cursor

Product page: [lumai.us/mcp/cursor](https://lumai.us/mcp/cursor)

## Where to connect

Cursor Settings → MCP → Add new global MCP server.

## Steps

1. Copy a Lumai API key from Workspace → API & MCP.
2. Add a new MCP server in Cursor with the JSON below (or merge into `~/.cursor/mcp.json`).
3. In Agent chat, ask for brand overview or next steps for a slug you track.

## Config

Ready-made file: [`../configs/cursor-mcp.json`](../configs/cursor-mcp.json)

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

After saving, reload MCP in Cursor if tools do not appear immediately.
