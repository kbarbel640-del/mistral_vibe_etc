# Vibe Suite

Monorepo für den Mistral Vibe Ökosystem — CLI-Agent, MCP-Wrapper, Remote-Bot und Konfigurationen.

## Struktur

```
vibe-suite/
├── apps/
│   ├── vibe-cli/          # Haupt-Agent (Python, TUI, ACP)
│   ├── vibe-mcp/          # MCP-Server Wrapper (Node.js)
│   └── remote-vibe/       # Discord-Bot für Fernsteuerung (TypeScript)
├── config/
│   ├── agents/            # 15+ Agent-Rollen (.toml)
│   └── prompts/
│       ├── roles/         # System-Prompts (CTO, Frontend, Symfony, ...)
│       └── tools/         # Tool-Prompts (web_search, python_linter)
├── docs/
│   └── usage/             # Vollständige CLI-Dokumentation
├── tools/
│   └── web_search/        # SearXNG-Integration + Python-Search-Tool
├── scripts/
│   └── validate_agents.sh # Sanity-Check für Agent-Konfigurationen
└── snippets/              # Brauchbare Code-Snippets (Indexierung, Screen-Share, ...)
```

## Quick Start

### vibe-cli (Haupt-Agent)

```bash
cd apps/vibe-cli
uv sync
source .venv/bin/activate
vibe
```

### vibe-mcp

```bash
cd apps/vibe-mcp
npm install
node index.js
```

### remote-vibe (Discord-Bot)

```bash
cd apps/remote-vibe/discord
pnpm install
pnpm dev
```

## Agenten

Die Agent-Konfigurationen liegen unter `config/agents/`. Jeder Agent hat:
- Modell-Alias (small / medium / large / local)
- Tool-Permissions (read-only, controlled-write, auto-approve)
- Rollen-spezifischen System-Prompt

Validierung:
```bash
./scripts/validate_agents.sh
```

## Lizenz

Siehe `apps/vibe-cli/LICENSE` (Apache 2.0) bzw. `apps/vibe-mcp/LICENSE` (GPL v3).
