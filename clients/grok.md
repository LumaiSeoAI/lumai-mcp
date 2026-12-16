# Lumai MCP for Grok

Product page: [lumai.us/mcp/grok](https://lumai.us/mcp/grok)

## Grok app

grok.com → Connectors → New Connector → Custom → URL `https://lumai.us/mcp/visibility` → authenticate with your Lumai API key / Bearer header.

## CLI

```bash
grok mcp add --transport http lumai https://lumai.us/mcp/visibility \
  --header "Authorization: Bearer ${LUMAI_API_KEY}"
```

## xAI API

```json
{
  "type": "mcp",
  "server_url": "https://lumai.us/mcp/visibility",
  "server_label": "lumai",
  "authorization": "YOUR_API_KEY"
}
```

App/CLI config is not shared with the API. Prefer a read-only key on Growth or Agency.
