---
type: subagent
title: Skill creation rejected: description exceeds 60-char budget
description: skill_manage create action, category mlops, skill name turboquant-mlx-serving
resource: agentmemory://observation/obs_mt9w777j_794cca96ef6e
tags: ["skill management", "MLOps", "TurboQuant-MLX", "Hermes model serving", "subagent"]
timestamp: 2026-08-26T09:29:37.084402+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

An attempt to create a new MLOps skill named turboquant-mlx-serving failed because the description field was 95 characters, exceeding the 60-character system-prompt budget. The error requires the description to be a single sentence starting with the trigger word and ending with a period, with all explanatory detail moved into the skill body. This matters because the skill index truncates long descriptions to 57 chars plus ellipsis, which would destroy the routing signal needed for model selection.

## Facts
- Action: create, category: mlops, skill name: turboquant-mlx-serving
- Error: Description is 95 chars; new skills must fit 60-char system-prompt budget
- Description must be one sentence, trigger word first, end with a period
- Skill index truncates longer descriptions to 57 chars + "...", destroying routing signal
- Detail must be moved into the skill body instead of the description field

## Concepts
- skill management
- MLOps
- TurboQuant-MLX
- Hermes model serving

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work`

_Importance: 5 · Confidence: 1_
