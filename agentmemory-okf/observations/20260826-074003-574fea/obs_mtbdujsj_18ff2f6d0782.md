---
type: Error
title: skill_manage create rejected: description too long
description: Mlops skill "tq-serve-debug" failed creation due to 67-char description exceeding 60-char system-prompt budget
resource: agentmemory://observation/obs_mtbdujsj_18ff2f6d0782
tags: ["skill_manage create", "description length constraint", "TurboQuant-MLX server debug", "error"]
timestamp: 2026-08-27T10:31:26.127959+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

Attempted to create an mlops skill named tq-serve-debug for debugging TurboQuant-MLX server hangs. The creation was rejected because the description field was 67 characters, exceeding the 60-character system-prompt budget. The description must be a single sentence starting with the trigger and ending with a period. Longer descriptions get truncated to 57 chars + "...", which destroys routing signal. Detail should be moved into the skill body instead.

## Facts
- Tool: skill_manage, action: create, category: mlops
- Skill name: tq-serve-debug — TurboQuant-MLX local server hangs debug guide
- Error: Description is 67 chars — new skills must fit the 60-char system-prompt budget
- Requirement: one sentence, trigger first, ends with a period
- Skill index truncates longer descriptions to 57 chars + "...", destroying routing signal
- Fix: move detail into skill body, shorten description

## Concepts
- skill_manage create
- description length constraint
- TurboQuant-MLX server debug

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `~/.hermes/profiles/*/config.yaml`
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
