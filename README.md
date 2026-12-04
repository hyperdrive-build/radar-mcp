# Radar MCP — App Store Opportunity Intelligence

Live US App Store Meltdown Index & Thin-SERP Finder for coding agents (**Claude Code**, **Codex**, **Cursor**, **Antigravity**, and any MCP client), built by **[Hyperdrive](https://hyperdrive.build/)**.

- **Web Index:** [radar.hyperdrive.build](https://radar.hyperdrive.build/)
- **Streamable HTTP MCP Endpoint:** `https://radar.hyperdrive.build/mcp`
- **Official MCP Registry:** `build.hyperdrive/radar`
- **Agent Skill Guide:** [radar.hyperdrive.build/SKILL.md](https://radar.hyperdrive.build/SKILL.md)
- **Methodology:** [radar.hyperdrive.build/method](https://radar.hyperdrive.build/method)

## Quick Connect (Zero Install)

### Claude Code
```bash
claude mcp add --transport http radar https://radar.hyperdrive.build/mcp
```

### Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.radar]
url = "https://radar.hyperdrive.build/mcp"
```

### Cursor / MCP JSON Config
```json
{
  "mcpServers": {
    "radar": {
      "url": "https://radar.hyperdrive.build/mcp"
    }
  }
}
```

### Local Stdio Mode (Live On-Demand Scans of Any App or Keyword)
Apple rate-limits App Store RSS/search from cloud IPs, so running the lightweight local stdio wrapper lets your agent scan any arbitrary US App Store app ID or keyword live:

```bash
curl -fsSLo ~/.local/share/radar-mcp.mjs https://radar.hyperdrive.build/radar-mcp.mjs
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
