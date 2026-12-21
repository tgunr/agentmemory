---
type: CommandRun
title: Failed to edit tq-serve-debug skill due to profile mismatch
description: skill_manage edit action rejected: skill exists in 'default' profile, active profile is 'ai'
resource: agentmemory://observation/obs_mtbf21cd_7b7b6a01b092
tags: ["skill_manage", "Hermes profiles", "cross_profile", "TurboQuant-MLX debugging", "tq_switch.sh", "commandrun"]
timestamp: 2026-08-27T11:05:15.082583+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 5
confidence: 1
---
# Summary

The skill_manage tool attempted to edit the tq-serve-debug skill but failed because the active Hermes profile is 'ai' while the skill resides in the 'default' profile. The error response provides the exact skill path and two resolution paths. The skill itself documents failure modes for TurboQuant-MLX local model servers including port mismatch, double-spawn orphans, and memory-pressure wedges.

## Facts
- skill_manage action 'edit' for skill 'tq-serve-debug' returned success: false
- Error: skill not found in active profile 'ai'; exists in profile 'default' at /Users/davec/.hermes/skills/mlops/tq-serve-debug
- Resolution: switch profiles via `hermes -p default` or operate via explicit file tools with cross_profile=True
- Skill documents debugging TurboQuant-MLX local server hangs for tq8/tq14/tq27 models on port 8000
- Root causes covered: config pointing at dead port (8080 vs 8000), double-spawn orphan (Errno 48), memory-pressure wedge on 32 GB Mac
- Server launched by tq_switch.sh, kept alive by launchd plist com.turboquant.serve (KeepAlive)

## Concepts
- skill_manage
- Hermes profiles
- cross_profile
- TurboQuant-MLX debugging
- tq_switch.sh

## Files
- `/Users/davec/.hermes/skills/mlops/tq-serve-debug`

_Importance: 5 · Confidence: 1_
