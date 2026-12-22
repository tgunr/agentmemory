---
type: Observation
title: tq-serve-debug skill viewed for TurboQuant-MLX server hangs
description: post_tool_call hook returning skill_view output for skill name tq-serve-debug
resource: agentmemory://observation/obs_mupwhoyl_8ece007ebdaa
tags: ["TurboQuant-MLX local model server debugging", "port conflict 8000 vs 8080", "double-spawn orphan process", "memory pressure swap thrashing MLX", "launchd KeepAlive plist", "observation"]
timestamp: 2026-10-01T19:01:47.803688+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the tq-serve-debug skill, which documents how to diagnose and fix TurboQuant-MLX local model servers (8B, 14B, 27B) that hang or return 500 errors. The skill identifies three priority root causes: wrong port in provider config (8080 vs 8000), double-spawn orphan processes fighting for port 8000, and memory-pressure swapping on 32 GB Macs. It provides concrete fixes including setting base_url to http://127.0.0.1:8000/v1 and a best-effort launchctl load pattern to avoid double spawning.

## Facts
- Skill name: tq-serve-debug, version 2, author davec, license MIT
- Purpose: debug any TQ local model (/tq8, /tq14, /tq27) server that hangs or returns HTTP 500 on /v1/chat/completions
- Server: turboquant_mlx.serve (or serve_vlm for 27B) launched by /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh, bound to 127.0.0.1:8000
- Kept alive by launchd plist com.turboquant.serve with KeepAlive
- Root cause 1: provider config points at :8080 while server binds :8000; fix base_url to http://127.0.0.1:8000/v1 in ~/.hermes/config.yaml and profiles/*/config.yaml
- Root cause 2: double-spawn orphan from || nohup fallback when launchctl load fails over SSH, causing OSError [Errno 48] Address already in use
- Root cause 3: memory-pressure wedge on 32 GB Mac where model weights evict to swap, RSS drops to few MB, generation hangs/thrashes
- Tags: turboquant, mlx, local-model, debugging, macos
- Related skills: turboquant-mlx-run, hermes-config-audit

## Concepts
- TurboQuant-MLX local model server debugging
- port conflict 8000 vs 8080
- double-spawn orphan process
- memory pressure swap thrashing MLX
- launchd KeepAlive plist

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/*/config.yaml`

_Importance: 5 · Confidence: 1_
