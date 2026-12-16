# Lumai MCP for ChatGPT

Product page: [lumai.us/mcp/chatgpt](https://lumai.us/mcp/chatgpt)

## Where to connect

ChatGPT settings → Connectors / MCP (where available on your plan).

## Steps

1. Create a Lumai API key under Workspace → API & MCP.
2. Add Lumai as an MCP server using the URL below and the Authorization header.
3. In a chat, ask for brand overview, rival comparison or top cited domains.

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

If your ChatGPT workspace uses a connector UI, paste the same URL and bearer token there.
