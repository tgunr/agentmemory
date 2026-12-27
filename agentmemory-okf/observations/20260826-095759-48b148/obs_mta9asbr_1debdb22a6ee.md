---
type: file_write
title: Wrote wedged-server diagnostic reference for TurboQuant MLX serving skill
description: New reference doc under turboquant-mlx-serving skill
resource: agentmemory://observation/obs_mta9asbr_1debdb22a6ee
tags: ["TurboQuant MLX serving", "wedged server diagnosis", "LaunchAgent KeepAlive recovery", "prompt-concurrency deadlock", "file_write"]
timestamp: 2026-08-26T15:36:19.429086+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 4
confidence: 1
---
# Summary

A new reference document was added to the TurboQuant MLX serving skill detailing a four-step recipe to diagnose and recover a wedged-but-alive local model server. It captures the key insight that a wedged server answers cheap endpoints like /v1/models instantly while hanging on real generation, and documents the launchctl-based recovery plus verification procedure.

## Facts
- Created /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/references/wedged-diagnostic.md (3329 bytes)
- Documents diagnosing a wedged-but-alive TurboQuant MLX server on :8000 via com.turboquant.serve LaunchAgent (KeepAlive)
- Wedged state: /v1/models returns 200 instantly while chat/completions hangs until timeout with empty body (HTTP=000)
- Common trigger: tq_switch.sh bounces ai.hermes.gateway while a generation is in flight with --prompt-concurrency 1, deadlocking mlx server
- Recovery: pkill turboquant_mlx.serve then launchctl load plist (KeepAlive respawn); fallback nohup command provided
- Health must be verified via actual chat/completions generation, not /v1/models
- Distinguishes wedged (process alive, low/idle CPU) from down (connection refused, no listener on :8000)

## Concepts
- TurboQuant MLX serving
- wedged server diagnosis
- LaunchAgent KeepAlive recovery
- prompt-concurrency deadlock

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/references/wedged-diagnostic.md`

_Importance: 4 · Confidence: 1_
