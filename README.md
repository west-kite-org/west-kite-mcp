<p align="center"><img src="assets/logo.png" width="96" alt="West Kite"></p>

# West Kite MCP server

**Real estate and geospatial data for the physical world, in any AI assistant.**

West Kite is the largest index of public and private real estate data, through one API and one remote [Model Context Protocol](https://modelcontextprotocol.io/) server:

- **141M parcels** in all 50 states and DC
- **29M+ building permits**
- **50M businesses** tracked
- **13,429 data sources**, each fact citing the one it came from
- **24 hours** to add a new dataset, with more added every week

Every property comes with its buildings, sales and mortgages, assessments and tax, zoning and planning, permits, owners and the companies behind them, and tenants. Around it: power, rail, roads and water; flood, wildfire and environmental risks; incentives, demographics and market trends; CMBS, SBA and recorded loans; distress filings; satellite land-change history and aerial imagery.

Ask your agent about any place in the US: research a property, screen a site, size a market, find businesses and facilities, follow the money, or export every parcel in a county that matches your filters as a CSV with an exact count. When a county doesn't publish something, West Kite says so instead of guessing.

This repository holds the connection details and registry metadata. The server is hosted by West Kite; nothing runs locally.

## Connect

**Server URL:** `https://app.westkite.com/mcp` (streamable HTTP)

Sign-in is OAuth 2.1 with dynamic client registration and client metadata documents. There is no API key to paste. It's free to start, with no card.

### Claude (claude.ai, Desktop)

Settings → Connectors → Add custom connector → paste `https://app.westkite.com/mcp`.

### Claude Code

```bash
claude mcp add --transport http west-kite https://app.westkite.com/mcp
```

### ChatGPT

Settings → Apps & Connectors → Create → paste `https://app.westkite.com/mcp`, authentication OAuth.

### Cursor

Install the [West Kite plugin](https://github.com/west-kite-org/cursor-plugin), or add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "west-kite": { "url": "https://app.westkite.com/mcp" }
  }
}
```

### VS Code

```json
{
  "servers": {
    "west-kite": { "type": "http", "url": "https://app.westkite.com/mcp" }
  }
}
```

### Codex CLI

```bash
codex mcp add west-kite --url https://app.westkite.com/mcp
```

### Any other client

Point it at `https://app.westkite.com/mcp`. Clients without remote support can use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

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
| `fetch` | Read a record by URL |
| `get_profile` | The signed-in member's profile and plan |

The hosted server is the source of truth for tool names and schemas.

## Example prompts

- "Every industrial parcel over 10 acres within 2 miles of a 230 kV substation in Maricopa County, as a CSV."
- "Screen this site for flood, wildfire, contamination and incentives: 2100 E Riverview Dr, Phoenix."
- "Building permits over $1M filed in Austin this year, grouped by contractor."
- "Comparable sales near this property in the last 24 months."
- "Who are the largest owners of multifamily in Fulton County?"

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
