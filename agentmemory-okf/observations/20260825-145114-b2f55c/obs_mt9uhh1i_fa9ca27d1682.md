---
type: discovery
title: TurboQuant-MLX Serving Troubleshooting Skill
description: Viewed skill mlops/turboquant-mlx-serving for MLX server hang fixes
resource: agentmemory://observation/obs_mt9uhh1i_fa9ca27d1682
tags: ["TurboQuant-MLX", "MLX serving troubleshooting", "QJL correction kernel", "KV cache deadlock", "Metal buffer cache", "discovery"]
timestamp: 2026-08-26T08:41:37.155132+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 6
confidence: 1
---
# Summary

The agent retrieved the turboquant-mlx-serving skill, which documents three common TurboQuant-MLX server hang patterns and their remediations. The skill covers QJL correction kernel deadlocks, KV cache initialization deadlocks, and Metal buffer cache exhaustion, providing specific code patches and command-line flag changes for each scenario.

## Facts
- Skill name: turboquant-mlx-serving, description: Use when TurboQuant-MLX serve hangs or returns HTTP 000
- QJL Correction Kernel Deadlock fix: add fast=True to load_turboquant() call in serve.py line ~444
- TurboQuantKVCache.__init__ Deadlock fix: remove --kv-k-bits, --kv-v-bits, --kv-min-tokens flags from launch command
- Metal Buffer Cache Limit fix: pass explicit --metal-cache-limit-gb value instead of relying on auto heuristic
- Diagnostic workflow includes checking logs, testing direct generation with fast=True, and inspecting server launch flags

## Concepts
- TurboQuant-MLX
- MLX serving troubleshooting
- QJL correction kernel
- KV cache deadlock
- Metal buffer cache

## Files
- `mlops/turboquant-mlx-serving`

_Importance: 6 · Confidence: 1_
