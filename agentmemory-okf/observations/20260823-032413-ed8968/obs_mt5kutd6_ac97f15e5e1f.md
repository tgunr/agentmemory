---
type: file_edit
title: Updated okf_bridge.py path reference in SKILL.md
description: Replaced agentmemory-kilo-hooks path with agentmemory-hooks path
resource: agentmemory://observation/obs_mt5kutd6_ac97f15e5e1f
tags: ["documentation path update", "bridge script migration", "file patch/edit", "file_edit"]
timestamp: 2026-08-23T09:00:58.792708+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 3
confidence: 1
---
# Summary

A patch operation updated a documentation reference in SKILL.md, renaming the okf_bridge.py script path from the kilo-hooks volume to the agentmemory-hooks volume. This reflects a reorganization of the bridge script location used for exporting AgentMemory observations into a git submodule mirror.

## Facts
- Path changed from `/Volumes/AI/agentmemory-kilo-hooks/okf_bridge.py` to `/Volumes/AI/agentmemory-hooks/okf-bridge.py`
- File modified: `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`
- Diff hunk at line 554 replaced the bridge script path in the AgentMemory → OKF section
- Lint status was skipped (no linter for .md files)

## Concepts
- documentation path update
- bridge script migration
- file patch/edit

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`

_Importance: 3 · Confidence: 1_
