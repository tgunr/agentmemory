---
type: discovery
title: TurboQuant-MLX Serving Skill Documentation
description: Viewing turboquant-mlx-serving skill under Hermes
resource: agentmemory://observation/obs_mtbl7ef6_8e00a994b2ff
tags: ["TurboQuant-MLX", "model serving", "Hermes", "QJL correction kernel deadlock", "TurboQuantKVCache", "Metal buffer cache", "serve.py", "discovery"]
timestamp: 2026-08-27T13:57:23.006559+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

Viewed the turboquant-mlx-serving skill documentation covering TurboQuant-MLX model serving under Hermes. The document details three common server hang patterns (QJL correction kernel deadlock, TurboQuantKVCache init deadlock, and Metal buffer cache exhaustion) with specific fixes involving fast=True, removing KV quantization flags, and setting explicit metal cache limits. This is reference documentation for troubleshooting the TurboQuant-MLX serve path.

## Facts
- Skill name: turboquant-mlx-serving; description: TurboQuant-MLX model serving and wiring under Hermes
- Hang pattern 1: QJL Correction Kernel Deadlock — serve.py calls load_turboquant without fast=True; fix: load_turboquant(model_path, lazy=lazy, fast=True)
- Hang pattern 2: TurboQuantKVCache.__init__ Deadlock — triggered by --kv-k-bits/--kv-v-bits/--kv-min-tokens flags calling mx.max().item(); fix: remove KV quantization flags
- Hang pattern 3: Metal Buffer Cache Limit — auto heuristic disables cache limit; fix: pass explicit --metal-cache-limit-gb
- Diagnostic workflow: check log for "Prompt processing progress" lines, test direct generation with fast=True, then inspect KV cache path

## Concepts
- TurboQuant-MLX
- model serving
- Hermes
- QJL correction kernel deadlock
- TurboQuantKVCache
- Metal buffer cache
- serve.py

## Files
- `turboquant-mlx-serving`

_Importance: 5 · Confidence: 1_
