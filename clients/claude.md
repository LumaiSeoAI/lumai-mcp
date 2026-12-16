# Lumai MCP for Claude

Product page: [lumai.us/mcp/claude](https://lumai.us/mcp/claude)

Lumai authenticates MCP with a **workspace API key** (OAuth for MCP is not available yet). Prefer a **read-only** key. Plans with access: **Growth** and **Agency**.

Endpoint: `https://lumai.us/mcp/visibility`

---

## Claude.ai

Settings → Connectors → **Add custom connector**.

1. Create a read-only key in Lumai → Workspace → API & MCP.
2. Add custom connector → URL: `https://lumai.us/mcp/visibility`.
3. Sign-in method: **API key** (not OAuth).
4. Paste the key. **Send as:** `Authorization: Bearer` — Claude adds `Bearer`; paste the key only.
5. Enable the connector in a chat (+ → Connectors) and ask about a brand.

Do **not** paste a JSON `mcpServers` block into Claude.ai. That format is for Claude Code / editors.

If there is no “API key” choice: **No sign-in** → Request header `authorization` = `Bearer YOUR_API_KEY`.

Docs: [Anthropic — custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

---

## Claude Desktop

Remote connectors use the **same** Claude.ai connector (Anthropic’s cloud calls Lumai). Set it up once on Claude.ai.

Optional local bridge (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "lumai": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://lumai.us/mcp/visibility",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

---

## Claude Code

One line (run outside a chat session):

```bash
claude mcp add --transport http lumai https://lumai.us/mcp/visibility --header "Authorization: Bearer YOUR_API_KEY"
```

Then `/mcp` inside Claude Code and confirm **Connected**.

---

## Limits & troubleshooting

| Topic | Detail |
|---|---|
| Rate limit | 120 requests / minute / key |
| Revoke | Workspace → API & MCP → Revoke |
| Verify | Ask “List my brands in Lumai” |
| 401 | Bad or revoked key |
| 403 | Plan lacks API and MCP access |
| 429 | Slow down |
