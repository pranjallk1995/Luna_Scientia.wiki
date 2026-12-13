## Getting started

Scientia runs on [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia). Clone both into one folder, then run
`./Luna_Sentia/luna.sh start scientia`. Open
<http://localhost:18508>. On one machine no `.env` is needed.

### A public address

Route one hostname to port 18508 (page) and one to 18008 (MCP), then set in `.env`, copied from `.env.example`:

| Variable | Value |
| --- | --- |
| `UI_PUBLIC_URL` | The page's public address |
| `MCP_PUBLIC_URL` | The MCP server's public address, without `/mcp`; assistants cannot discover its sign-in without it |
| `LUNA_SSO_URL` | Sentia's public sign-on address |
| `POSTGRES_PASSWORD` | Same as `LUNASCIENTIA_DB_PASSWORD` in Sentia's `.env` |
| `LUNAVISIA_COMPANION_TOKEN` | Same as in Visia's `.env`; entries' pictures are stored there |
| `LUNASCIENTIA_API_TOKEN` | Your own value, the same in Sentia's `.env` |

Connect an assistant to `<MCP_PUBLIC_URL>/mcp` and sign in.
