---
type: discovery
title: tq-serve-debug skill viewed for TurboQuant-MLX server hang debugging
description: skill_view tool invoked for skill name tq-serve-debug
resource: agentmemory://observation/obs_mtbn2kmq_51e46d88c5a5
tags: ["TurboQuant-MLX local server debugging", "tq-serve-debug", "launchd KeepAlive", "discovery"]
timestamp: 2026-08-27T14:49:37.005630+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 3
confidence: 1
---
# Summary

Viewed the tq-serve-debug skill which documents debugging TurboQuant-MLX local model server hangs across 8B/14B/27B sizes. The skill identifies three priority root causes: port mismatch (:8080 vs :8000), double-spawn orphan processes, and memory-pressure swapping on 32 GB Macs. It provides diagnostic steps and fixes, including a best-effort launchctl load pattern to prevent double-spawning.

## Facts
- Skill name: tq-serve-debug, version 2, author davec, license MIT
- Purpose: Debug when TQ local model servers (/tq8, /tq14, /tq27) hang or return 500 on chat/completions
- Server: turboquant_mlx.serve (serve_vlm for 27B), launched by tq_switch.sh, bound on 127.0.0.1:8000
- Kept alive by launchd plist com.turboquant.serve with KeepAlive
- Root cause 1: turboquant provider config points at :8080 while server binds :8000; fix base_url to http://127.0.0.1:8000/v1
- Root cause 2: Double-spawn leaves orphan process, OSError [Errno 48] Address already in use; fix uses launchctl load best-effort then only nohup if curl /v1/models fails
- Root cause 3: Memory-pressure wedge on 32 GB Mac, model weights evicted to swap causing thrashing
- Related skills: turboquant-mlx-run, hermes-config-audit
- Tags: turboquant, mlx, local-model, debugging, macos

## Concepts
- TurboQuant-MLX local server debugging
- tq-serve-debug
- launchd KeepAlive

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/*/config.yaml`

_Importance: 3 · Confidence: 1_
