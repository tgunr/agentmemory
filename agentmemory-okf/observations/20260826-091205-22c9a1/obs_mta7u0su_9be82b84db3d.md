---
type: Error
title: Skill creation rejected: description exceeds 60-char budget
description: skill_manage create, category mlops, skill turboquant-model-switch
resource: agentmemory://observation/obs_mta7u0su_9be82b84db3d
tags: ["skill creation constraints", "TurboQuant model switching", "Hermes gateway", "launchctl user domain", "global config vs profile config", "error"]
timestamp: 2026-08-26T14:55:17.643210+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

Attempted to create an MLOps skill for TurboQuant model switching in Hermes, but creation was rejected because the description field (184 chars) exceeded the 60-character system-prompt budget. The system requires descriptions to be a single sentence starting with the trigger and ending with a period; longer descriptions are truncated to 57 chars plus ellipsis, which destroys the routing signal. All implementation detail must reside in the skill body instead.

## Facts
- Action: create skill named turboquant-model-switch in category mlops
- Error: Description was 184 chars; new skills must fit a 60-char system-prompt budget (one sentence, trigger first, ends with period)
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying routing signal
- All implementation detail must be moved into the skill body instead of the description
- Skill content covers switching Hermes between local TurboQuant-MLX models (14B/27B/8B) and cloud kilocode/tencent/hy3:free
- Uses tq_switch.sh and model_edit.py under /Users/davec/MCP_Local/turboquant-mlx-work/
- Targets global ~/.hermes/config.yaml model: block, not profile sub-configs
- Gateway bounce uses launchctl kickstart -k "user/$(id -u)/ai.hermes.gateway"; gui/ domain silently fails over SSH
- model_edit.py does surgical line-based edits to avoid ruamel.yaml full-file re-dump issues

## Concepts
- skill creation constraints
- TurboQuant model switching
- Hermes gateway
- launchctl user domain
- global config vs profile config

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
