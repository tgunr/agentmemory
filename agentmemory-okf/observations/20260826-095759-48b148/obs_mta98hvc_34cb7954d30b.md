---
type: discovery
title: turboquant-mlx-serving skill documentation retrieved
description: Skill view for TurboQuant-MLX model serving under Hermes
resource: agentmemory://observation/obs_mta98hvc_34cb7954d30b
tags: ["TurboQuant-MLX model serving", "QJL correction kernel deadlock", "TurboQuantKVCache", "Metal buffer cache limit", "serve.py fast=True", "discovery"]
timestamp: 2026-08-26T15:34:32.561613+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

Retrieved the turboquant-mlx-serving skill documentation, which covers three common server hang patterns in TurboQuant-MLX serving under Hermes and their fixes: adding fast=True to load_turboquant to avoid QJL kernel deadlock, removing KV quantization flags to avoid TurboQuantKVCache deadlock, and setting an explicit Metal cache limit to prevent unbounded memory growth.

## Facts
- Skill name: turboquant-mlx-serving; description: TurboQuant-MLX model serving and wiring under Hermes
- QJL Correction Kernel Deadlock fix: serve.py ~line 444 must call load_turboquant(model_path, lazy=lazy, fast=True)
- TurboQuantKVCache.__init__ deadlock (line 136) triggered by --kv-k-bits/--kv-v-bits/--kv-min-tokens; fix is removing those KV quantization flags
- Metal buffer cache fix: pass explicit --metal-cache-limit-gb 4 instead of relying on 'auto' heuristic
- Diagnostic: check logs for "Prompt processing progress: 0/N" to identify prefill/cache hangs; test direct generation with fast=True
- References turboquant_mlx.serve, turboquant_mlx.generate.load_turboquant, tq_switch.sh / tqNN.sh scripts

## Concepts
- TurboQuant-MLX model serving
- QJL correction kernel deadlock
- TurboQuantKVCache
- Metal buffer cache limit
- serve.py fast=True

## Files
- `serve.py`
- `tq_switch.sh`
- `tqNN.sh`

_Importance: 5 · Confidence: 1_
