<p align="left"><a href="https://hyperdrive.build/"><img src="assets/hyperdrive-logo.png" alt="Hyperdrive" width="64" height="64" /></a></p>

# Radar MCP — App Store Intelligence & Review Monitor

[![Radar MCP connector](https://glama.ai/mcp/connectors/build.hyperdrive/radar/badges/score.svg)](https://glama.ai/mcp/connectors/build.hyperdrive/radar)

Live US App Store review meltdown tracker, keyword competition scanner, and ASO intelligence for coding agents (**Claude Code**, **Codex**, **Cursor**, **Antigravity**, and any MCP client), built by **[Hyperdrive](https://hyperdrive.build/)**.

- **Web Index:** [appstoreradar.com](https://appstoreradar.com/)
- **Streamable HTTP MCP Endpoint:** `https://appstoreradar.com/mcp`
- **Official MCP Registry:** `build.hyperdrive/radar`
- **Agent Skill Guide:** [appstoreradar.com/SKILL.md](https://appstoreradar.com/SKILL.md)
- **Methodology:** [appstoreradar.com/method](https://appstoreradar.com/method)

## Quick Connect (Zero Install)

### Claude Code
```bash
claude mcp add --transport http radar https://appstoreradar.com/mcp
```

### Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.radar]
url = "https://appstoreradar.com/mcp"
```

### Cursor / MCP JSON Config
```json
{
  "mcpServers": {
    "radar": {
      "url": "https://appstoreradar.com/mcp"
    }
  }
}
```

### Local Stdio Mode (Live On-Demand Scans of Any App or Keyword)
Apple rate-limits App Store RSS/search from cloud IPs, so running the lightweight local stdio wrapper lets your agent scan any US App Store app ID or keyword live:

```bash
curl -fsSLo ~/.local/share/radar-mcp.mjs https://appstoreradar.com/radar-mcp.mjs
claude mcp add radar -- node ~/.local/share/radar-mcp.mjs
```

## Available Tools

| Tool | Description |
|---|---|
| `list_meltdowns` | High-revenue US iOS apps whose latest reviews are turning 1–2★ (Meltdown Score 0–100). Filter by `genre`, `min_score`, or `query`. |
| `find_thin_serps` | Buyer-intent App Store keywords where #1 proves demand while #2–#5 are weak or lack a one-time lifetime unlock. |
| `get_app_dossier` | Full complaint breakdown (verbatim 1–2★ excerpts), IAP pricing ladder, ASO pack, and build prompt for an app. |
| `scan_keyword` | Top 10 US App Store results, weakness breakdown, autocomplete hints, #1's complaints, and ASO pack for a keyword. |

## License

MIT — © Hyperdrive ([hyperdrive.build](https://hyperdrive.build/))
