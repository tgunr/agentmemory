---
type: file_write
title: Documented `/optimize` dispatch mechanism
description: Wrote dispatch.md explaining skill scanner and quick_commands paths
resource: agentmemory://observation/obs_mt302wue_5d727f14e5c9
tags: ["slash command dispatch", "skill scanner", "quick_commands", "Hermes skills", "SKILL.md", "file_write"]
timestamp: 2026-08-21T13:43:52.256655+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

Wrote documentation explaining how the /optimize slash command is dispatched through two parallel paths—the skill scanner and quick_commands—capturing a past incident where removing the skill directory hid the command from the catalog. The file records that scanner visibility requires both a SKILL.md with a matching name field and an existing skill directory, making quick_commands necessary but not sufficient for /commands visibility.

## Facts
- File written to /Users/davec/.hermes/skills/autonomous-ai-agents/optimize/references/dispatch.md (2019 bytes, dirs created, verified)
- `/optimize` is available via skill scanner (primary) and quick_commands (backup)
- Skill scanner registers from ~/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md with name: optimize
- quick_commands.optimize runs python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1"
- Shared engine at classify/scripts/optimize.py serves both classify and optimize skills
- Commit 1c18b85 on 2026-08-13 deleted optimize/ skill dir, hiding /optimize from slash-command catalog
- Scanner visibility requires SKILL.md with matching name AND existing skill directory; quick_commands alone is insufficient

## Concepts
- slash command dispatch
- skill scanner
- quick_commands
- Hermes skills
- SKILL.md

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/references/dispatch.md`

_Importance: 4 · Confidence: 1_
