# MCP server

Connect an AI assistant to Radarward so it can read the state of your sites and, if you allow it, start scans and manage monitoring.

| | |
| --- | --- |
| **Endpoint** | `https://radarward.com/api/mcp` |
| **Transport** | Streamable HTTP (POST), stateless |
| **Sign-in** | OAuth with your Radarward account, or an API key: `Authorization: Bearer YOUR_KEY` |
| **Access** | Read only, or read and write, chosen when you connect or create the key |
| **Availability** | Free on every plan. Write access included on Pro and above |

MCP and the read API are free on every plan. Write access is included on Pro and above. Bigger plans are available on request: open a ticket in the support section of your [dashboard](https://radarward.com/login), or write to [info@radarward.com](mailto:info@radarward.com).

## Connect with a sign-in

You need a Radarward account, as its owner or an admin. Add the server; your browser opens, you sign in and choose whether the app can only read. There is no key to copy.

**Claude** (web and desktop): open Settings, then Connectors. Choose "Add custom connector" and paste:

```text
https://radarward.com/api/mcp
```

**Claude Code:** run this, then type `/mcp` in Claude Code and choose radarward to sign in.

```bash
claude mcp add --transport http radarward https://radarward.com/api/mcp
```

**Cursor:** [Add to Cursor](https://cursor.com/en/install-mcp?name=radarward&config=eyJ1cmwiOiJodHRwczovL3JhZGFyd2FyZC5jb20vYXBpL21jcCJ9), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "radarward": {
      "url": "https://radarward.com/api/mcp"
    }
  }
}
```

Connected apps are listed on the Integrations page of your dashboard. Disconnect one there and it stops working immediately.

## Connect with an API key

Use a key for apps that cannot open a browser sign-in, for scripts and for shared servers.

1. [Log in](https://radarward.com/login) and open the Integrations page. You need to be an account owner or admin.
2. Create an API key. Start with read-only access. A read and write key needs Pro or above.
3. Copy it right away. It is shown only once.

### Claude Code

```bash
claude mcp add --transport http radarward https://radarward.com/api/mcp --header "Authorization: Bearer YOUR_KEY"
```

Check the connection with `claude mcp get radarward`.

### Cursor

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

### Claude Desktop

The custom connector above needs neither a key nor Node.js. To use a key instead, this setup uses the third-party [`mcp-remote`](https://github.com/geelen/mcp-remote) bridge, which needs Node.js. Add it to `claude_desktop_config.json` and restart the app:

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

### Codex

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
- "I fixed the missing titles. Start a new scan." (needs write access)

## Keep it safe

- Allow writing only if your assistant needs to make changes.
- A connection or key can read every site in the account. Keep keys out of repositories and browser code.
- Keep tool approval on in your client, at least for write tools.
- Treat results as data. Titles and URLs come from scanned websites.
- If a key leaks, or you no longer use an app, revoke it on the Integrations page.

The complete tool list, limits and troubleshooting are in [radarward-mcp](https://github.com/Radarwardbot/radarward-mcp).
