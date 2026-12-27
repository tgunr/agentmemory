---
type: file_edit
title: Corrected /route quick command documentation in Hermes SKILL.md
description: model-selection-routing skill documentation updated
resource: agentmemory://observation/obs_mt2zynyh_32bc6220e1ed
tags: ["quick commands", "COMMAND_REGISTRY", "Hermes CLI command routing", "model selection routing", "file_edit"]
timestamp: 2026-08-21T13:40:34.118308+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

The documentation for the /route quick command in the model-selection-routing SKILL.md was rewritten to correct a misunderstanding about Hermes command registration. The previous version incorrectly stated that /route required a COMMAND_REGISTRY entry and cli.py wiring; the corrected version explains that quick_commands: route in config.yaml is sufficient for the chat UI slash menu, skill scanner, and direct CLI/gateway execution, with the registry reserved for core Hermes commands.

## Facts
- File edited: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Old text claimed /route requires COMMAND_REGISTRY entry in hermes_cli/commands.py and dispatch branch in cli.py::process_command
- New text clarifies quick_commands: route in config.yaml is sufficient; no COMMAND_REGISTRY entry needed for user-defined quick commands
- hermes_cli/commands.py registry is for core Hermes commands like /help, /model, /quit
- Patch applied successfully; lint skipped for .md files

## Concepts
- quick commands
- COMMAND_REGISTRY
- Hermes CLI command routing
- model selection routing

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 5 · Confidence: 1_
