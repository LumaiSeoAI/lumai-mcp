# Security

- Prefer a **read-only** API key for agents, editors, and CI.
- Keys act as the person who created them. When that person leaves the workspace, keys stop working.
- Lumai stores a **hash** of the key — the secret is shown only once at creation.
- Rate limit: **120 requests / minute / key**.
- Never commit real keys. Use `.env` (see [`.env.example`](./.env.example)) or your client’s secret store.
- MCP tools are **read-only**; they cannot create brands, change prompts, or mutate billing.

Report product security issues via [lumai.us/support](https://lumai.us/support).
