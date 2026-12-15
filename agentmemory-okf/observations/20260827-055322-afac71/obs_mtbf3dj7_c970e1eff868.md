---
type: FileRead
title: Read SKILL.md for tq-serve-debug
description: Examining documentation for TurboQuant-MLX server debugging
resource: agentmemory://observation/obs_mtbf3dj7_c970e1eff868
tags: ["mlops debugging", "TurboQuant-MLX", "local model server", "memory pressure", "fileread"]
timestamp: 2026-08-27T11:06:17.536755+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 3
confidence: 1
---
# Summary

The agent read the documentation for the tq-serve-debug skill. This skill is designed to troubleshoot hangs or 500 errors in local TurboQuant-MLX model servers across different sizes.

## Facts
- Skill name: tq-serve-debug
- Target models: /tq8, /tq14, /tq27 (8B, 14B, 27B)
- Symptoms: 500 errors, timeouts, or hangs on POST /v1/chat/completions
- Common failure modes: double-spawn or memory pressure
- Infrastructure: Uses tq_switch.sh and port :8000

## Concepts
- mlops debugging
- TurboQuant-MLX
- local model server
- memory pressure

## Files
- `/Users/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md`

_Importance: 3 · Confidence: 1_
