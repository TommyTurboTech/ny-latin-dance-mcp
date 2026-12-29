# NY Latin Dance Directory MCP Server

Remote Model Context Protocol (MCP) server manifest, setup guide, and tool documentation for **NY Latin Dance Directory MCP** (`com.dance-directory/nyc-latin-dance-mcp` v1.0.0) from [NY Latin Dance Directory](https://dance-directory.com/).

- **Hosted Remote MCP Endpoint:** `https://dance-directory.com/mcp` (Streamable HTTP, JSON-RPC 2.0, stateless, free, zero auth, CORS enabled)
- **Interactive Docs:** [https://dance-directory.com/mcp/](https://dance-directory.com/mcp/)
- **Official MCP Registry:** [com.dance-directory/nyc-latin-dance-mcp](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.dance-directory%2Fnyc-latin-dance-mcp) (`v1.0.0`, active)
- **Registry Manifest (`server.json`):** [https://dance-directory.com/mcp/server.json](https://dance-directory.com/mcp/server.json) (mirrored in [`server.json`](./server.json))
- **Automated Agent Setup Guide:** [`llms-install.md`](./llms-install.md)
- **License:** MIT ([`LICENSE`](./LICENSE))

## Overview

NY Latin Dance Directory's hosted Remote MCP server gives AI assistants live read-only access to approved NYC and Long Island salsa, bachata, cumbia, and merengue socials, clubs, classes, workshops, live music nights, and congresses across Manhattan, Brooklyn, Queens, the Bronx, Staten Island, and Long Island.

Every timestamp is returned in **12-hour US Eastern Time (`America/New_York`)** with canonical `dance-directory.com` event links. Listings with no organizer-stated cover charge explicitly report `"Price not listed by organizer"` instead of guessing. All 4 tools declare `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, and `openWorldHint: false`.

## Available Live Read-Only Tools (4)

| Tool | Inputs | Description |
|---|---|---|
| `find_salsa_bachata_tonight` | `style` (`salsa`, `bachata`, `both`, `any`), `borough` (e.g. `Manhattan`, `Brooklyn`, `Queens`, `Bronx`, `Long Island`, `Staten Island`, `Astoria`, `Midtown`), `limit` (1 to 50, default 25) | Return tonight's approved NYC and Long Island salsa and bachata socials, classes, and live music in 12-hour Eastern Time with canonical `dance-directory.com` links. |
| `get_weekend_socials` | `style` (`salsa`, `bachata`, `both`, `any`), `borough`, `limit` (1 to 50, default 25) | Return upcoming Friday through Sunday salsa and bachata socials and club nights across NYC and Long Island in 12-hour Eastern Time. |
| `search_nyc_dance_events` | `keyword` (venue, event name, DJ/instructor, neighborhood, or day), `style` (`salsa`, `bachata`, `both`), `type` (`social`, `class`, `workshop`, `live_music`, `congress`), `borough`, `max_price` (USD; `0` for free only), `limit` (1 to 50, default 20) | Search all upcoming approved NYC and Long Island Latin dance events with structured filters and cover price caps. |
| `get_borough_schedule` | `borough` (omit for all six areas), `style`, `days` (1 to 30, default 14), `events_per_borough` (1 to 15, default 5) | Return upcoming approved event counts and listings grouped by borough and county (Manhattan, Brooklyn, Queens, Bronx, Long Island, Staten Island) in 12-hour Eastern Time. |

## Client Setup (Zero Auth)

No API key, account, or local build step is required. Point your MCP client to `https://dance-directory.com/mcp`.

### Cline (`cline_mcp_settings.json`)

Add this entry inside `mcpServers` in your Cline MCP settings file (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "ny-latin-dance": {
      "type": "streamableHttp",
      "url": "https://dance-directory.com/mcp",
      "disabled": false,
      "autoApprove": [
        "find_salsa_bachata_tonight",
        "get_weekend_socials",
        "search_nyc_dance_events",
        "get_borough_schedule"
      ]
    }
  }
}
```

### Claude.ai, Claude Desktop & Claude Code

- **Claude.ai:** Open `Settings -> Connectors -> Add custom connector`, enter `https://dance-directory.com/mcp`, and choose Authentication: None.
- **Claude Code CLI:**

```bash
claude mcp add --transport http ny-latin-dance https://dance-directory.com/mcp
```

- **Claude Desktop (`claude_desktop_config.json`):**

```json
{
  "mcpServers": {
    "ny-latin-dance": {
      "url": "https://dance-directory.com/mcp"
    }
  }
}
```

### Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "ny-latin-dance": {
      "url": "https://dance-directory.com/mcp"
    }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "ny-latin-dance": {
      "serverUrl": "https://dance-directory.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "ny-latin-dance": {
      "type": "http",
      "url": "https://dance-directory.com/mcp"
    }
  }
}
```

### ChatGPT (Custom MCP Connector / Developer Mode)

In `Settings -> Apps & Connectors -> Create`, configure:

```json
{
  "name": "NY Latin Dance Directory",
  "url": "https://dance-directory.com/mcp",
  "transport": "streamable-http",
  "authentication": "none"
}
```

## Quick `curl` Smoke Test

```bash
curl -sS -X POST https://dance-directory.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"find_salsa_bachata_tonight","arguments":{"borough":"Manhattan"}}}'
```

## Privacy & Data Notice

- **Stateless & Zero Tracking:** This remote MCP server requires no authentication, sets no cookies, runs no user tracking, and stores no request data.
- **Approved Public Listings Only:** Responses come exclusively from live approved public event records on [dance-directory.com](https://dance-directory.com/), with all times in 12-hour Eastern Time (`America/New_York`).

## Links

- Website: [https://dance-directory.com/](https://dance-directory.com/)
- Interactive MCP Documentation: [https://dance-directory.com/mcp/](https://dance-directory.com/mcp/)
- Official MCP Registry Entry: [com.dance-directory/nyc-latin-dance-mcp](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.dance-directory%2Fnyc-latin-dance-mcp)
- Maintainer: AuraLogic Inc.
