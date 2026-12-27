---
type: file_edit
title: Added slash command dispatch caveat to SKILL.md
description: hermes-config-layering skill documentation
resource: agentmemory://observation/obs_mtf8hx4d_0dbcc6e3db40
tags: ["slash command dispatch", "skill registry", "quick_commands sync", "hermes-slash-command-dispatch", "file_edit"]
timestamp: 2026-08-30T03:12:43.497360+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

A documentation patch added an important caveat to the hermes-config-layering SKILL.md explaining that syncing quick_commands ensures commands execute across profiles but does not make them visible in the desktop slash-command autocomplete popover, which requires registration in the skill registry. The edit notes that /route is quick_command-only and lacks popover visibility, requiring a skill shim or complete.slash fix. A warning flags that a sibling subagent also modified this file without this agent reading it first.

## Facts
- Appended CAVEAT block to /Users/davec/.hermes/skills/configuration/hermes-config-layering/SKILL.md at line 146
- Caveat states sync-quick-commands.py guarantees execution parity only; command.dispatch reads quick_commands so commands run in all profiles
- Desktop / autocomplete popover is built from get_skill_commands() skill registry, not quick_commands
- /classify and /optimize are registered skill commands; /route is quick_command-only and needs a skill shim or complete.slash fix
- References hermes-slash-command-dispatch Root cause #3
- Warning: file was modified by sibling subagent 43a4d5a5-0c5a-46aa-bc48-4a22c5ae68dd; this agent never read it
- Lint status skipped (no linter for .md files)

## Concepts
- slash command dispatch
- skill registry
- quick_commands sync
- hermes-slash-command-dispatch

## Files
- `/Users/davec/.hermes/skills/configuration/hermes-config-layering/SKILL.md`

_Importance: 5 · Confidence: 1_
