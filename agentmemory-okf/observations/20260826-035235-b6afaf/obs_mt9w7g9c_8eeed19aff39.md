---
type: discovery
title: TurboQuant-MLX serving troubleshooting skill viewed
description: Skill retrieved via skill_view for hang/HTTP 000 issues
resource: agentmemory://observation/obs_mt9w7g9c_8eeed19aff39
tags: ["TurboQuant-MLX serving troubleshooting", "QJL deadlock", "KV cache deadlock", "Metal buffer cache limit", "serve.py", "discovery"]
timestamp: 2026-08-26T09:29:48.812749+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

The agent viewed the turboquant-mlx-serving skill, which documents troubleshooting steps for TurboQuant-MLX server hangs and HTTP 000 errors. The skill covers three common deadlock patterns—QJL Correction Kernel, TurboQuantKVCache initialization, and Metal buffer cache exhaustion—with specific fixes involving serve.py patches and launch flag modifications. This knowledge is directly applicable to resolving TurboQuant-MLX serving instability.

## Facts
- Skill name: turboquant-mlx-serving
- Description: Use when TurboQuant-MLX serve hangs or returns HTTP 000
- QJL Correction Kernel deadlock fix: add fast=True to load_turboquant() call in serve.py line ~444
- TurboQuantKVCache deadlock fix: remove --kv-k-bits/--kv-v-bits/--kv-min-tokens flags from launch command
- Metal Buffer Cache fix: pass explicit --metal-cache-limit-gb to bound cache instead of auto heuristic
- Diagnostic workflow: check logs for Prompt processing progress, test direct generation, check server launch flags

## Concepts
- TurboQuant-MLX serving troubleshooting
- QJL deadlock
- KV cache deadlock
- Metal buffer cache limit
- serve.py

_Importance: 5 · Confidence: 1_
