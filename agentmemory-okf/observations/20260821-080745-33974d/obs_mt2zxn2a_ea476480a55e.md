---
type: file_edit
title: Corrected /route slash command surfacing documentation
description: Replaced documentation asserting COMMAND_REGISTRY requirement with quick_commands-only setup
resource: agentmemory://observation/obs_mt2zxn2a_ea476480a55e
tags: ["slash commands", "quick_commands config.yaml", "commands.catalog RPC", "Hermes skill scanner", "file_edit"]
timestamp: 2026-08-21T13:39:46.303366+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

The patch replaced documentation that incorrectly instructed adding /route to hermes_cli/commands.py and cli.py dispatch. The corrected doc clarifies that a single quick_commands: route entry in config.yaml is sufficient for /route to appear in chat commands, skill scanner, and direct execution, and that COMMAND_REGISTRY wiring is unnecessary for user-defined quick commands.

## Facts
- File patched: //Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/slash-command-surfacing.md
- /route is configured via quick_commands: route in config.yaml, not via COMMAND_REGISTRY in hermes_cli/commands.py
- /route surfaces in chat UI slash menu (commands.catalog RPC → quick_commands bucket), skill scanner (agent.skill_commands.scan_skill_commands()), and direct CLI: python3 scripts/router.py "<prompt>"
- COMMAND_REGISTRY is only for core Hermes commands (/help, /model, /quit), not user-defined quick commands
- Gateway commands.catalog handler is tui_gateway/methods_tools.py:_commands_catalog; chat UI dispatch is createSlashHandler.ts via slash.exec RPC

## Concepts
- slash commands
- quick_commands config.yaml
- commands.catalog RPC
- Hermes skill scanner

## Files
- `//Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/slash-command-surfacing.md`

_Importance: 5 · Confidence: 1_
