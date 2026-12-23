# Installing the West Kite MCP server

West Kite is a hosted, remote MCP server. There is nothing to clone, build or run locally.

- Server URL: `https://app.westkite.com/mcp`
- Transport: streamable HTTP
- Auth: OAuth 2.1 with dynamic client registration. The client opens a West Kite sign-in page; the user signs in (free account, no card) and approves. No API key or environment variables.

## Cline

Add this to `~/.cline/data/settings/cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "west-kite": {
      "type": "streamableHttp",
      "url": "https://app.westkite.com/mcp"
    }
  }
}
```

Cline doesn't open the sign-in page by itself. The user has to select Authenticate under `west-kite` in Cline's MCP servers list or, in the CLI, run `cline mcp` and choose Authorize OAuth.

If the client can't complete OAuth for remote servers, use `mcp-remote` instead:

```json
{
  "mcpServers": {
    "west-kite": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://app.westkite.com/mcp"]
    }
  }
}
```

## Check it works

Ask: "Use West Kite to find the parcel at 1600 Pennsylvania Ave NW, Washington, DC." The `search` tool should return a property ID.
