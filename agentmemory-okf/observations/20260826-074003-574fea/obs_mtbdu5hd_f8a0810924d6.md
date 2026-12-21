---
type: Error
title: tq-serve-debug skill creation rejected — description exceeds 60-char limit
description: skill_manage create action in mlops category returned validation error
resource: agentmemory://observation/obs_mtbdu5hd_f8a0810924d6
tags: ["skill creation validation", "description length constraint", "TurboQuant-MLX debug", "mlops", "double-spawn orphan", "launchd com.turboquant.serve", "error"]
timestamp: 2026-08-27T10:31:07.580562+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

A request to create the "tq-serve-debug" skill in the mlops category was rejected because its 68-character description exceeded the 60-character system-prompt budget. The skill body contains a detailed runbook for diagnosing and fixing TurboQuant-MLX local server hangs, including port mismatch (8080 vs 8000), double-spawn orphan processes fighting for :8000, and memory pressure worker crash-loops. The description must be rewritten as a single trigger-first sentence ending in a period, with all detail relocated to the skill body.

## Facts
- Skill name: tq-serve-debug; category: mlops; action: create
- Error: description is 68 chars — new skills must fit 60-char system-prompt budget
- Description constraint: one sentence, trigger first, ends with a period
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying routing signal
- Detail must be moved into the skill body, not the description
- Skill body covers TurboQuant-MLX server hang debugging: port mismatch (8080 vs 8000), double-spawn orphan, memory pressure wedge
- Server: turboquant_mlx.serve / serve_vlm, bound on :8000 via tq_switch.sh, launchd plist com.turboquant.serve
- Fix procedure warns never to use pkill -f (self-matches SSH shell); kill by exact PID instead

## Concepts
- skill creation validation
- description length constraint
- TurboQuant-MLX debug
- mlops
- double-spawn orphan
- launchd com.turboquant.serve

_Importance: 4 · Confidence: 1_
