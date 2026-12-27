---
type: FileRead
title: Read optimize SKILL.md procedure documentation
description: /Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md lines 28-57 of 161
resource: agentmemory://observation/obs_mur9c9ph_641d8930aaa0
tags: ["AI agent optimization workflow", "optimize.py apply pattern", "agentmemory permanent server rule", "fileread"]
timestamp: 2026-10-02T17:49:15.936979+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

Read the optimize skill documentation describing the end-to-end procedure for running the optimize script, saving suggestions, and applying them. The key architectural constraint is that agentmemory is the only permanent server, and suggestions are persisted in the Hermes home directory alongside config.yaml rather than in profile-specific directories.

## Facts
- File is 161 lines, 9262 bytes; read was truncated at line 57 (offset=58 to continue)
- Procedure step 2 runs python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "<prompt>"
- optimize.py saves prompt + suggestion to get_hermes_home()/.optimize_last.json (same directory as config.yaml, not profiles/<active>/)
- optimize.py shows unified suggestion and asks apply/modify/reject in interactive shell; non-interactive prints and saves for follow-up apply
- From chat slash box, re-apply with python3 .../optimize.py --apply-last
- Permanent rule: agentmemory is the ONLY permanent server; an apply must respect this

## Concepts
- AI agent optimization workflow
- optimize.py apply pattern
- agentmemory permanent server rule

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`

_Importance: 4 · Confidence: 1_
