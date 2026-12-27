---
type: FileRead
title: Skill dispatch reference: slash command registration requirements
description: Read dispatch.md lines 14-58 explaining how /optimize is registered via SKILL.md and quick_commands
resource: agentmemory://observation/obs_mur9c9pl_82a408929fc3
tags: ["skill scanner registration", "quick_commands exec type", "SKILL.md name field requirement", "slash command catalog", "fileread"]
timestamp: 2026-10-02T17:49:15.939920+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

Read the dispatch reference documentation for the optimize skill, which explains that slash command registration requires both a SKILL.md with a matching name field and the skill directory existing under ~/.hermes/skills/. A prior cleanup commit removed the skill directory assuming quick_commands was sufficient, which broke /optimize visibility in the scanner. The document serves as a warning against redundant skill directory removal.

## Facts
- config.yaml quick_commands.optimize points to python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1" with type: exec
- The shared engine script is classify/scripts/optimize.py, used by both classify and optimize skills
- For scanner visibility, a skill must have a SKILL.md with matching name: field AND exist as a directory in ~/.hermes/skills/
- Commit 1c18b85 on 2026-08-13 deleted the optimize/ skill dir, causing /optimize to vanish from the slash command catalog despite quick_commands existing
- quick_commands entry is necessary but not sufficient for scanner visibility
- File has 104 total lines; read showed lines 14-58, truncated at offset 58

## Concepts
- skill scanner registration
- quick_commands exec type
- SKILL.md name field requirement
- slash command catalog

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/references/dispatch.md`

_Importance: 5 · Confidence: 1_
