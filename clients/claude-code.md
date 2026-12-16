# Lumai MCP for Claude Code

Product page: [lumai.us/mcp/claude-code](https://lumai.us/mcp/claude-code)

## One-line install

```bash
claude mcp add --transport http lumai https://lumai.us/mcp/visibility \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Then `/mcp` inside Claude Code → confirm **Connected**.

## Or .mcp.json

```json
{
  "mcpServers": {
    "lumai": {
      "type": "http",
      "url": "https://lumai.us/mcp/visibility",
      "headers": {
        "Authorization": "Bearer ${LUMAI_API_KEY}"
      }
    }
  }
}
```

Claude Code expands `${VAR}`. Cursor uses `${env:VAR}` — do not mix them.

Claude.ai / Desktop: [clients/claude.md](./claude.md)
