---
type: FileRead
title: /optimize slash command dispatch documentation
description: Read dispatch.md explaining how /optimize is registered via skill scanner and quick_commands
resource: agentmemory://observation/obs_mt32ryvd_05109b26dcf1
tags: ["slash command dispatch", "skill scanner", "quick_commands", "SKILL.md", "fileread"]
timestamp: 2026-08-21T14:59:20.516966+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Read dispatch.md documenting how the /optimize slash command is surfaced in Hermes. The file explains the primary skill scanner path and backup quick_commands path, notes the shared optimize.py engine, and records a past incident where removing the skill directory broke scanner registration, establishing that SKILL.md plus directory presence is required for catalog visibility.

## Facts
- /optimize is dispatched through two paths: skill scanner (primary) and config.yaml quick_commands (backup fallback)
- Skill scanner registers /optimize from SKILL.md at ~/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md with name: optimize
- quick_commands.optimize executes python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1" as type exec
- Shared engine script is classify/scripts/optimize.py, used by both classify and optimize skills
- Commit 1c18b85 on 2026-08-13 deleted the optimize/ skill directory, causing /optimize to vanish from the slash command catalog
- Scanner visibility requires a skill directory with SKILL.md containing matching name: field; quick_commands alone is not sufficient

## Concepts
- slash command dispatch
- skill scanner
- quick_commands
- SKILL.md

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/references/dispatch.md`

_Importance: 4 · Confidence: 1_
