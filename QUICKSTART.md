# Quick start — connect any agent in 60 seconds

1. **Account** — [Register](https://lumai.us/register) (free plan available).
2. **API key** — Workspace → **API & MCP** → create a **read-only** key → copy once.
3. **Paste config** into your client (replace `YOUR_API_KEY`):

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

| Client | Guide | Live page |
|---|---|---|
| Claude | [clients/claude.md](./clients/claude.md) | [lumai.us/mcp/claude](https://lumai.us/mcp/claude) |
| ChatGPT | [clients/chatgpt.md](./clients/chatgpt.md) | [lumai.us/mcp/chatgpt](https://lumai.us/mcp/chatgpt) |
| Claude Code | [clients/claude-code.md](./clients/claude-code.md) | [lumai.us/mcp/claude-code](https://lumai.us/mcp/claude-code) |
| Codex | [clients/codex.md](./clients/codex.md) | [lumai.us/mcp/codex](https://lumai.us/mcp/codex) |
| Cursor | [clients/cursor.md](./clients/cursor.md) | [lumai.us/mcp/cursor](https://lumai.us/mcp/cursor) |
| Grok | [clients/grok.md](./clients/grok.md) | [lumai.us/mcp/grok](https://lumai.us/mcp/grok) |

4. **Try a prompt:** *“How did we do against rivals on Perplexity this month?”*

## Ready-made configs

- Generic: [`configs/mcp.json`](./configs/mcp.json)
- Cursor: [`configs/cursor-mcp.json`](./configs/cursor-mcp.json)

## What the agent can do

Seven **read-only** tools: `list_brands`, `brand_overview`, `prompt_performance`, `competitor_comparison`, `top_sources`, `next_steps`, `search_answers`.

Nothing can write to your workspace through MCP.
