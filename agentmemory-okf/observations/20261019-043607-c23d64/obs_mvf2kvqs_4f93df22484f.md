---
type: discovery
title: Skill Discovery: tq-serve-debug
description: Debugging guide for TurboQuant-MLX local model server issues
resource: agentmemory://observation/obs_mvf2kvqs_4f93df22484f
tags: ["TurboQuant-MLX", "local model debugging", "memory pressure", "process orchestration", "MLX", "discovery"]
timestamp: 2026-10-19T09:46:28.654348+00:00
source: agentmemory
session_id: 20261019_043607_c23d64
importance: 5
confidence: 1
---
# Summary

Discovered the 'tq-serve-debug' skill which provides a diagnostic framework for when TurboQuant MLX local models hang or return 500 errors. It identifies port mismatches, double-spawned processes, and memory pressure as the primary root causes.

## Facts
- Target models: /tq8, /tq14, /tq27 (8B, 14B, 27B sizes)
- Standard port: 8000 (check if configs incorrectly point to 8080)
- Common failure: Double-spawn creates orphan processes with [Errno 48] Address already in use
- Common failure: Memory pressure/swap thrashing causes low RSS despite model being "active"
- Server managed via launchd plist: com.turboquant.serve
- Management script: ~/MCP_Local/turboquant-mlx-work/tq_switch.sh

## Concepts
- TurboQuant-MLX
- local model debugging
- memory pressure
- process orchestration
- MLX

## Files
- `~/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/*/config.yaml`

_Importance: 5 · Confidence: 1_
