---
type: Fact
title: # local-e7a93e5e94cbebce7e38d2a80c5208365133757e13ba0ceeec0d64028cf45153

source
description: # local-e7a93e5e94cbebce7e38d2a80c5208365133757e13ba0ceeec0d64028cf45153

source: hermes
session_id: local-e7a93e5e94cbebce7e38d2a80c5208365133757e13ba0ceeec0d64028cf45153
resource: hermes://session/l
resource: agentmemory://memory/mem_my8i0uvm_8b9fee8468c8
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-30T09:24:20.011Z
source: agentmemory
strength: 7
---
# Content

# local-e7a93e5e94cbebce7e38d2a80c5208365133757e13ba0ceeec0d64028cf45153

source: hermes
session_id: local-e7a93e5e94cbebce7e38d2a80c5208365133757e13ba0ceeec0d64028cf45153
resource: hermes://session/local-e7a93e5e94cbebce7e38d2a80c5208365133757e13ba0ceeec0d64028cf45153

# Conversation

- **Session ID:** `local-e7a93e5e94cbebce7e38d2a80c5208365133757e13ba0ceeec0d64028cf45153`
- **Source:** cron
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-29T09:17:01Z
- **Messages:** 9
- **CWD:** `/Users/davec`
- **Tokens:** 4209 in / 1181 out
- **Est. cost:** $0.0010

---

### 👤 User — 2026-12-29T09:17:02Z

[IMPORTANT: The user has invoked the "kilo-agentmemory-integration" skill, indicating they want you to follow its instructions. The full skill content is loaded below.]

---
name: kilo-agentmemory-integration
description: Repair and wire Kilo Code sessions into AgentMemory.
---

# Kilo ↔ AgentMemory Integration

## Verified facts (2026-08-11)
- Hook scripts: `/Volumes/AI/agentmemory-hooks/` (MOVED from
  `agentmemory-kilo-hooks/` in the 2026-08-23 rename; `okf_*` scripts are
  Hermes-facing and were renamed to `mirror-okf.sh`/`okf-bridge.py`).
  Contains `session-start.sh`, `session-end.sh`, `agentmemory-wrapper.sh`,
  `cleanup-stale-sessions.sh`. They POST `session/start`+`session/end` to AM
  MCP (HTTP `127.0.0.1:3111`).
- **Limitation:** hooks use throwaway IDs (`ses_$(date)_$$`) and capture NO
  transcript content — envelope only, no `remember`/`observe`.
- AM is SOURCE; OKF bundles are read-only mirror (AM→OKF), not reverse.
- History ingestion = OKF→AM indexer: `~/.hermes/scripts/okf_to_agentmemory.py`.
- Reference session: `20260718_061804_159701` (June 18 coexistence design).

## Reorg breakage (2026-08-11)
1. Hooks relocated: `Servers/` prefix dropped.
2. Kilo `mcp_settings.json` is `{"mcpServers": {}}` — NO `agentmemory` entry
   (`.backup` only has generic memory/basic-memory). Kilo can't call AM via MCP.
3. Kilo Code *hook* wiring was NOT preserved (nothing under kilocode settings
   references `agentmemory-wrapper`; `custom_modes.yaml` is unrelated modes).
4. Result: Kilo sessions no longer roll into AM.

## Verify
```bash
ls -ld /Volumes/AI/agentmemory-hooks
cat "$HOME/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/settings/mcp_settings.json"
SECRET=$(grep '^AGENTMEMORY_SECRET=' ~/.agentmemory/.env | tail -1 | cut -d= -f2-)
curl -s -X POST http://127.0.0.1:3111/agentmemory/search -H "Authorization: Bearer $SECRET" \
  -H "Content-Type: application/json" -d '{"query":"source:kilo","limit":5}'
pgrep -fl 'dist/index.mjs' || echo "AM REST worker NOT RUNNING"
```

## Repair
1. Re-point any absolute references to `/Volumes/AI/agentmemory-hooks/`
   (renamed from `agentmemory-kilo-hooks/` in the 2026-08-23 rename; the Hermes-facing
   `okf_*` scripts moved to `mirror-okf.sh`/`okf-bridge.py`).
2. Register the `agentmemory` MCP server in Kilo `mcp_settings.json` pointing
   at `agentmemory-wrapper.sh`; verify wrapper resolves `/Volumes/AI/agentmemory/dist`.
3. Restart Kilo / reload VS Code. Start a Kilo session; confirm `session/start`
   hits AM (`query: source:kilo` sessions, or tail AM logs).
4. For transcript capture (not just envelope) rely on the OKF→AM indexer run
   after every consolidation.

## `/am` slash command (chat-UI search)
Registered as a `quick_command` in config.yaml (NOT a core TUI patch — per
AGENTS.md, capability goes at the edge). Set via:
`hermes config set quick_commands.am "command: python3 ~/.hermes/scripts/am.py \"$@\"\ntype: exec"`
Script: `~/.hermes/scripts/am.py` (stdlib only). Subcommands:
- `/am search <query> [--limit N] [--source kilo|hermes]`
- `/am grep <session-id> [--limit N]` — dump a past session by id (Kilo UUID
  or Hermes id); searches `session_id:<id>` and only keeps hits whose facts
  contain the id (avoids fuzzy false positives on miss).
- `/am recall <query>` (alias for search)
- `/am status` (AM health + vector size)
- `/am remember <text>` (push a note into AM)
Uses AM's real `concepts` filter (not keyword `source:`), so `--source hermes`
returns ONLY hermes-tagged docs. Secret read from LAST AGENTMEMORY_SECRET=
line in ~/.agentmemory/.env.
quick_commands are read per-command by the gateway — no restart need
