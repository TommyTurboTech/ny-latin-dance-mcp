# Automated Setup Guide for Cline & AI Coding Agents (`ny-latin-dance`)

This file provides step-by-step instructions for Cline and other AI coding agents to configure the **NY Latin Dance Directory MCP** remote server (`com.dance-directory/nyc-latin-dance-mcp` v1.0.0).

## Key Facts Before Installing

- **Server Type:** Hosted Remote MCP Server (Streamable HTTP, JSON-RPC 2.0)
- **Endpoint URL:** `https://dance-directory.com/mcp`
- **Local Dependencies:** None. Do **not** clone a repository, install npm/Python packages, or launch a local stdio process.
- **Authentication / Environment Variables:** None. No API keys, OAuth tokens, or environment variables are needed.
- **Tools Exposed (4, all read-only):**
  - `find_salsa_bachata_tonight`
  - `get_weekend_socials`
  - `search_nyc_dance_events`
  - `get_borough_schedule`

## Step 1: Add the Remote Server to Your MCP Configuration

### For Cline (`cline_mcp_settings.json`)

Locate the user's `cline_mcp_settings.json` file and merge the `"ny-latin-dance"` block under `"mcpServers"` without overwriting existing entries:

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

### For Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "ny-latin-dance": {
      "url": "https://dance-directory.com/mcp"
    }
  }
}
```

### For Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "ny-latin-dance": {
      "serverUrl": "https://dance-directory.com/mcp"
    }
  }
}
```

### For VS Code (`.vscode/mcp.json`)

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

### For Claude Code

```bash
claude mcp add --transport http ny-latin-dance https://dance-directory.com/mcp
```

## Step 2: Verify Connectivity

Confirm the remote endpoint returns `HTTP 200` and lists all 4 live read-only tools:

```bash
curl -sS -X POST https://dance-directory.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

Expected response contains `find_salsa_bachata_tonight`, `get_weekend_socials`, `search_nyc_dance_events`, and `get_borough_schedule`, each with `readOnlyHint: true`.

## Step 3: Optional Functional Smoke Test

```bash
curl -sS -X POST https://dance-directory.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_borough_schedule","arguments":{"days":7}}}'
```

## Notes for Agents

- All event times are returned in 12-hour US Eastern Time (`America/New_York`).
- Never invent cover prices, venues, or start times; events without a stated cover charge report `"Price not listed by organizer"`.
- Canonical documentation: `https://dance-directory.com/mcp/`
- Official MCP Registry manifest: `https://dance-directory.com/mcp/server.json`
