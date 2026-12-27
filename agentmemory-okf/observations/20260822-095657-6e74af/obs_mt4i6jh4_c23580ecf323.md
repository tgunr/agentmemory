---
type: FileRead
title: Read slash-command surfacing documentation for /route
description: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/slash-command-surfacing.md
resource: agentmemory://observation/obs_mt4i6jh4_c23580ecf323
tags: ["slash command surfacing", "quick_commands config", "command registry", "skill scanner", "Hermes gateway RPC", "fileread"]
timestamp: 2026-08-22T14:58:20.821650+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

Read documentation explaining how the `/route` slash command surfaces in this Hermes setup. The command is wired through `quick_commands` in config.yaml rather than the core COMMAND_REGISTRY, appearing in the chat UI catalog, skill scanner, and CLI. This clarifies that user-defined commands do not require registry wiring reserved for core Hermes commands.

## Facts
- `/route` is configured via `quick_commands: route` in config.yaml, not via COMMAND_REGISTRY
- quick_commands entry exposes `/route` through the chat UI slash command menu, skill scanner, and direct CLI execution
- The gateway's `commands.catalog` RPC handler (`tui_gateway/methods_tools.py:_commands_catalog`) reads `quick_commands` and exposes them as a "User commands" bucket
- `createSlashHandler.ts` matches `/route` against `catalog.canon` and dispatches via `slash.exec` RPC
- COMMAND_REGISTRY in `hermes_cli/commands.py` is only for core Hermes commands (e.g. `/help`, `/model`, `/quit`), not user-defined quick commands
- The router script runs at `python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1"`
- Skill scanner auto-registers commands if a `SKILL.md` with matching `name:` exists in `~/.hermes/skills/`

## Concepts
- slash command surfacing
- quick_commands config
- command registry
- skill scanner
- Hermes gateway RPC

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/slash-command-surfacing.md`

_Importance: 3 · Confidence: 1_
