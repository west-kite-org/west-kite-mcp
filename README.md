<p align="center"><img src="assets/logo.png" width="96" alt="West Kite"></p>

# West Kite MCP server

[![West Kite MCP server on AI Agents Listing](https://aiagentslisting.com/west-kite-mcp-server/badge.svg?claim=c89c7fd2a0d035c435d2144c4a9b3b5d)](https://aiagentslisting.com/mcp/west-kite-mcp-server)

**The data API for the physical world.**

West Kite is the data API for the physical world, giving people and AI agents the information they need to understand any location, property or piece of infrastructure. From land, buildings and ownership to energy, transport, environmental risks and economic activity, West Kite brings thousands of fragmented data sources together through a single API and MCP server. Across industries including real estate, construction, energy, infrastructure, finance and insurance, teams use West Kite to identify opportunities, evaluate sites, assess risks, understand markets and make better decisions about the physical world. West Kite provides nationwide US coverage, drawing on over 13,000 data sources, with every fact traceable to its original source.

Ask your agent about any place in the US: evaluate a site, research a property, size a market, find businesses and infrastructure nearby, or export every parcel in a county that matches your filters as a CSV. When a source doesn't publish something, West Kite says so instead of guessing.

This repository holds the connection details and registry metadata. The server is hosted by West Kite; nothing runs locally.

## Connect

**Server URL:** `https://app.westkite.com/mcp` (streamable HTTP)

Sign-in is OAuth 2.1 with dynamic client registration and client metadata documents. There is no API key to paste. It's free to start, with no card.

When West Kite opens in your browser, sign in or create an account, then select Allow.

### Claude (claude.ai, Desktop)

[Add West Kite to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=West%20Kite&connectorUrl=https%3A%2F%2Fapp.westkite.com%2Fmcp) → Add → Connect, then sign in. Or open [Connectors](https://claude.ai/customize/connectors) → Add → Add custom connector → paste `https://app.westkite.com/mcp`.

On Team and Enterprise, an Owner [adds it for the organization](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=West%20Kite&connectorUrl=https%3A%2F%2Fapp.westkite.com%2Fmcp) first, then members connect it from [their connectors](https://claude.ai/customize/connectors/yours).

### Claude Code

```bash
claude mcp add --transport http --scope user west-kite https://app.westkite.com/mcp
claude mcp login west-kite
```

To sign in from inside a session, run `/mcp` and choose `west-kite`.

### ChatGPT

On the web, [Plugins](https://chatgpt.com/plugins) → + → Add custom MCP server → name it West Kite, paste `https://app.westkite.com/mcp`, authentication OAuth → accept the risk warning → Create as a plugin. Install it and sign in, then type `@` in a new chat to use it. Some plans and workspaces don't allow custom servers.

### Cursor (now Grok Build)

Add to `~/.cursor/mcp.json` and restart the app:

```json
{
  "mcpServers": {
    "west-kite": { "url": "https://app.westkite.com/mcp" }
  }
}
```

Then open Customize → MCPs and sign in to `west-kite`. The [West Kite plugin](https://github.com/west-kite-org/cursor-plugin) isn't in the marketplace yet.

### VS Code

Run `MCP: Add Server` from the Command Palette → HTTP → paste `https://app.westkite.com/mcp` → name it `west-kite` → Global → Copilot Global. Select Authenticate when asked to sign in.

Or add to `~/.copilot/mcp-config.json`, which Copilot CLI also reads:

```json
{
  "mcpServers": {
    "west-kite": { "type": "http", "url": "https://app.westkite.com/mcp", "tools": ["*"] }
  }
}
```

### Codex CLI

```bash
codex mcp add west-kite --url https://app.westkite.com/mcp
```

This opens your browser to sign in. If it doesn't, run `codex mcp login west-kite`.

### Gemini CLI

```bash
gemini extensions install https://github.com/west-kite-org/west-kite-mcp
```

Then run `/mcp auth west-kite` in Gemini CLI to sign in. Gemini CLI itself [no longer accepts personal Google accounts](https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals).

### Any other client

Point it at `https://app.westkite.com/mcp`. The [connection guide](https://westkite.com/docs/connect) covers more clients. Clients without remote support can use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "west-kite": { "command": "npx", "args": ["-y", "mcp-remote", "https://app.westkite.com/mcp"] }
  }
}
```

## Tools

A fixed set of 12 tools with the same coverage as the REST API. New data arrives as new record types, not new tools.

| Tool | What it does |
| --- | --- |
| `search` | Turn an address, APN, place, building or owner name into property IDs |
| `get` | Read properties with the parts you need: overview, buildings, sales, loans, assessments, tax, zoning, permits, planning, owner, tenancy, insurance, energy, image and more |
| `find` | List any record type with filters, sorting and counts: properties, sales, permits, loans, CMBS, distress filings, listings, businesses, facilities, infrastructure, market series |
| `export` | A whole market as a CSV link with its total and sources |
| `lookup` | Named things at one place: nearest substations, rail, highways and water, flood zones, safety, building codes, construction cost, zoning district |
| `report` | Site screen (environmental, hazard, incentive, buildability) or demographics for an area or ring |
| `catalog` | What West Kite holds: every type, coverage by state and county, and every source |
| `research` | Start research on the people behind an owner |
| `contacts` | Contact details found by research |
| `request` | Ask for a dataset West Kite doesn't have yet |
| `fetch` | Read the full record for one ID from `search` |
| `get_profile` | The signed-in member's profile and plan |

The hosted server is the source of truth for tool names and schemas.

## Example prompts

- "Every industrial parcel over 10 acres within 2 miles of a 230 kV substation in Maricopa County, as a CSV."
- "Screen this site for flood, wildfire, contamination and incentives: 1850 E Riverview Dr, Phoenix."
- "Building permits over $1M filed in Austin this year, grouped by contractor."
- "Comparable sales near this property in the last 24 months."
- "Who are the largest owners of multifamily in Fulton County, Georgia?"

## Links

- Website: https://westkite.com
- MCP docs: https://westkite.com/mcp
- API reference: https://westkite.com/docs/api
- OpenAPI: https://api.westkite.com/v1/openapi.json
- llms.txt: https://westkite.com/llms.txt
- Official MCP Registry: `com.westkite/mcp`
- Contact: hello@westkite.com

## License

The contents of this repository are MIT licensed. Data served by West Kite carries the licence of its source; see each record's provenance.
