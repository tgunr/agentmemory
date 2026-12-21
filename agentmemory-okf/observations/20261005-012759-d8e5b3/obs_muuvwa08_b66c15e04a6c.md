---
type: CommandRun
title: Skill duplicate drift check and quick_commands listing
description: Compared 9 skill SKILL.md files across local and alpha volumes; listed quick_commands from hermes config
resource: agentmemory://observation/obs_muuvwa08_b66c15e04a6c
tags: ["file hash comparison", "skill drift detection", "quick_commands config", "hermes skills", "commandrun"]
timestamp: 2026-10-05T06:43:59.526174+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

Executed a Python script via hermes_tools terminal to compare MD5 hashes of duplicate SKILL.md files between /Users/davec/.hermes/skills and /Volumes/alpha/sources/hermes-knowledge/skills. Found two drifted skills requiring sync attention. Also dumped quick_commands from ~/.hermes/config.yaml showing command mappings for skill and script execution.

## Facts
- 2 of 9 skill pairs drifted: model-selection-routing (5fcd7ddf vs e37a6c2f) and hermes-workspace-context (79b6c8b1 vs 9dcefc9a)
- 7 skill pairs identical: apply, classify, file-organizer, mcp-builder, skill-creator, model-switch, session-transfer
- file-organizer/mcp-builder/skill-creator duplicates are within /Users/davec/.hermes/skills (kilocode/rare/mcp), not cross-volume
- Drifted model-selection-routing: local 2026-09-27 vs alpha 2026-09-20; drifted hermes-workspace-context: local 2026-10-01 vs alpha 2026-09-20
- Config quick_commands include /action, /am, /apply, /apply-show, /classify, /coding, /general, /llamacpp-swap, /mini-restore, /mini-suspend, /model-switch, /optimize, /project-detect, /project-list, /project-stats

## Concepts
- file hash comparison
- skill drift detection
- quick_commands config
- hermes skills

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`

_Importance: 5 · Confidence: 1_
