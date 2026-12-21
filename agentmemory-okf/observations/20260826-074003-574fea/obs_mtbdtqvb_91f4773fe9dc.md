---
type: Error
title: Skill creation rejected: description exceeds 60-char limit
description: skill_manage action=create category=mlops
resource: agentmemory://observation/obs_mtbdtqvb_91f4773fe9dc
tags: ["skill management", "skill description length constraint", "TurboQuant-MLX server debugging", "mlops", "error"]
timestamp: 2026-08-27T10:30:48.645338+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

The agent attempted to create an mlops skill for debugging TurboQuant-MLX local server hangs triggered by /tq14, /tq27, and /tq08, but skill_manage rejected it because the description field was 72 characters, exceeding the 60-character system-prompt budget. The error instructs that descriptions must be a single sentence starting with the trigger and ending with a period, with all diagnostic detail moved into the skill body.

## Facts
- skill_manage create failed; description was 72 chars, over the 60-char system-prompt budget
- Skill index truncates descriptions to 57 chars + "...", destroying routing signal
- Skill content covers TurboQuant-MLX local server hang debugging triggered by /tq14, /tq27, /tq08
- Server binds :8000 via turboquant_mlx.serve / serve_vlm, launched by tq_switch.sh
- System requires one-sentence description starting with trigger and ending with a period; detail belongs in skill body

## Concepts
- skill management
- skill description length constraint
- TurboQuant-MLX server debugging
- mlops

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
