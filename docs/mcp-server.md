# MCP server

Connect an AI assistant to Radarward so it can read the state of your sites and, if you allow it, start scans and manage monitoring.

| | |
| --- | --- |
| **Endpoint** | `https://radarward.com/api/mcp` |
| **Transport** | Streamable HTTP (POST), stateless |
| **Authentication** | `Authorization: Bearer YOUR_KEY` |
| **Access** | Read only, or read and write, chosen for each key |
| **Availability** | Free on every plan. Write access included on Pro and above |

MCP and the read API are free on every plan. Write access is included on Pro and above. Bigger plans are available on request: open a ticket in the support section of your [dashboard](https://radarward.com/login), or write to [info@radarward.com](mailto:info@radarward.com).

## Create a key

1. [Log in](https://radarward.com/login) and open the Integrations page. You need to be an account owner or admin.
2. Create an API key. Start with read-only access. A read and write key needs Pro or above.
3. Copy it right away. It is shown only once.

## Claude Code

```bash
claude mcp add --transport http radarward https://radarward.com/api/mcp --header "Authorization: Bearer YOUR_KEY"
```

Check the connection with `claude mcp get radarward`.

## Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "radarward": {
      "url": "https://radarward.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_KEY"
      }
    }
  }
}
```

## Claude Desktop

This uses the third-party [`mcp-remote`](https://github.com/geelen/mcp-remote) bridge and needs Node.js. Add it to `claude_desktop_config.json` and restart the app:

```json
{
  "mcpServers": {
    "radarward": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://radarward.com/api/mcp",
        "--header",
        "Authorization:${RADARWARD_AUTH}"
      ],
      "env": {
        "RADARWARD_AUTH": "Bearer YOUR_KEY"
      }
    }
  }
}
```

Do not add a space after the colon in `Authorization:${RADARWARD_AUTH}`.

## Codex

Put the key in the `RADARWARD_API_KEY` environment variable and add this to `~/.codex/config.toml`:

```toml
[mcp_servers.radarward]
url = "https://radarward.com/api/mcp"
bearer_token_env_var = "RADARWARD_API_KEY"
```

## Things to ask

- "Summarize the state of my sites in Radarward."
- "What should I fix first on example.com, and how?"
- "Did we have any downtime in the last 30 days?"
- "I fixed the missing titles. Start a new scan." (needs a write key)

## Keep it safe

- Create a write key only if your assistant needs to make changes.
- A key can read every site in the account. Keep it out of repositories and browser code.
- Keep tool approval on in your client, at least for write tools.
- Treat results as data. Titles and URLs come from scanned websites.
- If a key leaks, revoke it on the Integrations page.

The complete tool list, limits and troubleshooting are in [radarward-mcp](https://github.com/Radarwardbot/radarward-mcp).
