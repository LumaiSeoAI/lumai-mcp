# Lumai MCP

Connect [Lumai](https://lumai.us) to Claude, ChatGPT, Claude Code, Codex, Cursor, Grok, and any MCP client.

Lumai tracks whether AI assistants name your brand. The **MCP server** exposes seven **read-only** tools so your agent can read mention rates, rivals, citations, and next steps — without changing anything in your workspace.

| | |
|---|---|
| Product | [lumai.us](https://lumai.us) |
| API & MCP overview | [lumai.us/features/api](https://lumai.us/features/api) |
| MCP endpoint | `https://lumai.us/mcp/visibility` |
| Auth | Bearer API key from **Workspace → API & MCP** |

## Quick start (60 seconds)

1. Sign up at [lumai.us/register](https://lumai.us/register) (free plan available).
2. Open **Workspace → API & MCP** and create a **read-only** key. Copy it once.
3. Add this server to your client config (replace `YOUR_API_KEY`):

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

4. Ask your agent: *“How did we do against rivals on Perplexity this month?”*

Ready-made snippets: [`configs/`](./configs/). Per-client guides: [`clients/`](./clients/).

## Tools (all read-only)

| Tool | What it returns |
|---|---|
| `list_brands` | Brands in the workspace |
| `brand_overview` | Rates, ranges, and trend for a brand |
| `prompt_performance` | How each question is doing, per engine |
| `competitor_comparison` | Your brand vs every rival |
| `top_sources` | Domains the engines cite |
| `next_steps` | Ranked opportunities |
| `search_answers` | Search stored AI answers |

Nothing can write to your workspace through MCP.

## Client guides

- [Claude](./clients/claude.md) · [lumai.us/mcp/claude](https://lumai.us/mcp/claude)
- [ChatGPT](./clients/chatgpt.md) · [lumai.us/mcp/chatgpt](https://lumai.us/mcp/chatgpt)
- [Claude Code](./clients/claude-code.md) · [lumai.us/mcp/claude-code](https://lumai.us/mcp/claude-code)
- [Codex](./clients/codex.md) · [lumai.us/mcp/codex](https://lumai.us/mcp/codex)
- [Cursor](./clients/cursor.md) · [lumai.us/mcp/cursor](https://lumai.us/mcp/cursor)
- [Grok](./clients/grok.md) · [lumai.us/mcp/grok](https://lumai.us/mcp/grok)

## REST API

Prefer plain HTTP? Same key works with the REST API:

```bash
curl -sS https://lumai.us/api/v1/brands \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Docs: [lumai.us/features/api](https://lumai.us/features/api)

## Security

- Prefer a **read-only** key for agents and CI.
- Keys act as the person who created them; when they leave the workspace, keys stop working.
- Lumai stores a hash of the key — it is shown only once at creation.
- Rate limit: **120 requests / minute / key**.

## Repository layout

```
QUICKSTART.md          # 60-second connect for any client
clients/               # Per-client guides (Claude, ChatGPT, …)
configs/mcp.json       # Generic MCP snippet
configs/cursor-mcp.json
.env.example           # Local key placeholder (do not commit secrets)
SECURITY.md
LICENSE
```

## FAQ

**Do I need a paid plan?**  
A free plan works for trying MCP. Higher plans unlock more brands, prompts, and history — see [pricing](https://lumai.us/pricing).

**Can MCP change my workspace?**  
No. All seven tools are read-only.

**Where do I get the key?**  
Workspace → **API & MCP**. Prefer a read-only key for agents.

**REST instead of MCP?**  
Same bearer key: `GET https://lumai.us/api/v1/brands` — overview at [features/api](https://lumai.us/features/api).

**Rate limits?**  
120 requests / minute / key. Details in [SECURITY.md](./SECURITY.md).

## Support

- Product: [lumai.us/support](https://lumai.us/support)
- Docs issues: GitHub Issues in this repository
- Live MCP pages: [lumai.us/mcp/claude](https://lumai.us/mcp/claude) · [chatgpt](https://lumai.us/mcp/chatgpt) · [claude-code](https://lumai.us/mcp/claude-code) · [codex](https://lumai.us/mcp/codex) · [cursor](https://lumai.us/mcp/cursor) · [grok](https://lumai.us/mcp/grok)

## License

Documentation in this repository is © Lumai. Product terms: [lumai.us/terms](https://lumai.us/terms).

Claude, ChatGPT, Codex, Cursor, Grok and related marks are trademarks of their owners. Lumai is not affiliated with them.
