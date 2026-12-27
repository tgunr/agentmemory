---
type: Error
title: Skill creation rejected: description exceeds 60-char budget
description: skill_manage create action for hermes-slash-commands in autonomous-ai-agents
resource: agentmemory://observation/obs_mt4j860y_cb5d8ed4a704
tags: ["skill management", "description length constraint", "Hermes slash commands", "quick_commands dispatch", "error"]
timestamp: 2026-08-22T15:27:36.319420+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

A skill_manage create call for hermes-slash-commands failed because its 249-character description exceeds the 60-character system-prompt budget. The skill index truncates long descriptions to 57 chars plus ellipsis, which destroys routing signal, so the detail must be moved into the skill body and the description reduced to a single sentence under 60 chars ending with a period.

## Facts
- Skill name: hermes-slash-commands, version 1.0.0, category autonomous-ai-agents
- Error: Description is 249 chars; new skills must fit 60-char system-prompt budget (one sentence, trigger first, ends with period)
- Skill index truncates longer descriptions to 57 chars + '...', destroying routing signal
- Fix: move detail into skill body; keep description to one sentence under 60 chars
- Skill covers Hermes slash command dispatch: core registry, quick_commands (exec/alias only), plugin commands, skill bundles, skill commands
- Quick commands support only type: exec and type: alias; type: slash is invalid
- $1/$@ arg substitution must be patched in cli.py, gateway/run.py, and tui_gateway/methods_tools.py

## Concepts
- skill management
- description length constraint
- Hermes slash commands
- quick_commands dispatch

## Files
- `hermes_cli/commands.py`
- `hermes_cli/plugins.py`
- `agent/skill_bundles.py`
- `agent/skill_commands.py`
- `cli.py`
- `gateway/run.py`
- `tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
