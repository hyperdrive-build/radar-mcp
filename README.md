<p align="left"><a href="https://hyperdrive.build/"><img src="assets/hyperdrive-logo.png" alt="Hyperdrive" width="64" height="64" /></a></p>

# Radar MCP — App Store Intelligence & Review Monitor

[![Radar MCP connector](https://glama.ai/mcp/connectors/build.hyperdrive/radar/badges/score.svg)](https://glama.ai/mcp/connectors/build.hyperdrive/radar)

Live US App Store review meltdown tracker, keyword competition scanner, and ASO intelligence for coding agents (**Claude Code**, **Codex**, **Cursor**, **Antigravity**, and any MCP client), built by **[Hyperdrive](https://hyperdrive.build/)**.

- **Web Index:** [appstoreradar.com](https://appstoreradar.com/)
- **Free ASO Keyword Popularity & 100-Char Packer (Zero Login):** [appstoreradar.com/tools/keyword-packer/](https://appstoreradar.com/tools/keyword-packer/) — Search 8,171 official US Apple Search Ads terms across 16 App Store categories & pack Apple's 100-byte keyword field locally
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

## More from Hyperdrive (Local-First Tools, CLI & MCP)

[![7-Day Free Mac DMG Early Access · Ends Dec 27](https://img.shields.io/badge/Free%20Mac%20DMG%20Early%20Access-Ends%20Dec%2027%20PST-059669?style=flat)](https://hyperdrive.build/free-today) [![Homebrew Tap · 7 Mac Casks](https://img.shields.io/badge/Homebrew%20Tap-7%20Apple%20Silicon%20Casks-111111?style=flat&logo=homebrew&logoColor=white)](https://github.com/hyperdrive-build/homebrew-tap) [![Official MCP Registry · 39 Servers](https://img.shields.io/badge/Official%20MCP%20Registry-39%20Live%20Servers-0f766e?style=flat)](https://registry.modelcontextprotocol.io/v0/servers?search=hyperdrive-build) [![skills.sh · 46 Agent Skills](https://img.shields.io/badge/skills.sh-46%20Agent%20Skills-1d4ed8?style=flat)](https://github.com/hyperdrive-build/.github#agent-skills-skillssh--46-installable-skills)

- **7-Day Free Mac DMG Early Access (Ends Sun Dec 27, 2026 · 23:59 PST):** Try **[Statements](https://statementspdf.com/)** (local bank PDF-to-QBO/Excel), **[Lightspeak](https://lightspeak.dev/)** (offline Apple Silicon MLX dictation), **[ClearTake](https://cleartakevideo.com/)** (auto-zoom Mac screen studio), **[Deckcut](https://deckcut.com/)**, and **[Roomier](https://useroomier.com/)** via `brew tap hyperdrive-build/tap` or **[hyperdrive.build/free-today](https://hyperdrive.build/free-today)**.
- **46 Agent Skills (`skills.sh`):** `npx skills add hyperdrive-build/.github` — install any Hyperdrive skill into Claude Code, Codex, or Cursor in one command.
- **39 Official Streamable HTTP MCP Servers:** Browse the full zero-auth catalog at [`github.com/hyperdrive-build`](https://github.com/hyperdrive-build).

## License

MIT — © Hyperdrive ([hyperdrive.build](https://hyperdrive.build/))
