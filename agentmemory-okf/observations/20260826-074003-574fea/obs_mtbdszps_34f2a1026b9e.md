---
type: Error
title: Skill creation failed: description exceeds 60-char limit
description: skill_manage create action for tq-serve-debug (mlops category)
resource: agentmemory://observation/obs_mtbdszps_34f2a1026b9e
tags: ["skill management", "description length constraint", "system prompt budget", "error"]
timestamp: 2026-08-27T10:30:13.452946+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

An attempt to create the tq-serve-debug debugging skill via skill_manage was rejected because its description was 92 characters, over the 60-character limit. The system requires a one-sentence trigger-first description ending in a period, with all explanatory detail placed in the skill body instead.

## Facts
- Skill name: tq-serve-debug; category: mlops
- Error: description is 92 chars, exceeds the 60-char system-prompt budget
- Required format: one sentence, trigger first, ends with a period
- Skill index truncates descriptions over 60 chars to 57 chars + '...', destroying routing signal
- Detail must be moved into the skill body instead of the description

## Concepts
- skill management
- description length constraint
- system prompt budget

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
