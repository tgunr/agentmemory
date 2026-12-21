---
type: discovery
title: TurboQuant-MLX serving hang patterns and fixes
description: Skill retrieved for TurboQuant-MLX model serving and wiring under Hermes.
resource: agentmemory://observation/obs_mta8t008_60fb56dd1fd3
tags: ["TurboQuant-MLX", "Metal buffer cache limit", "KV cache quantization", "QJL correction kernel", "load_turboquant fast=True", "Hermes model serving", "faulthandler traceback", "mlx_lm generate", "discovery"]
timestamp: 2026-08-26T15:22:29.543250+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 7
confidence: 1
---
# Summary

The agent loaded the turboquant-mlx-serving skill, which documents three common TurboQuant-MLX server hang causes and their fixes under Hermes: a missing fast=True flag in serve.py's QJL load, KV quantization flags causing a Metal eval deadlock in TurboQuantKVCache.__init__, and an auto metal cache limit that turns off buffering. This knowledge helps diagnose and correct hangs when adding or wiring tqNN models.

## Facts
- serve.py line ~444 calls load_turboquant(model_path, lazy=lazy) without fast=True; the QJL correction kernel deadlocks on certain architectures such as Qwen3-14B TQ4, causing server accepts requests but never generates tokens with "Prompt processing progress: 0/N".
- Fix for QJL deadlock: patch serve.py to call load_turboquant(model_path, lazy=lazy, fast=True); verify with direct generation via ./.venv/bin/python using load_turboquant(..., fast=True) and mlx_lm generate with max_tokens=10.
- --kv-k-bits 8 --kv-v-bits 3 --kv-min-tokens 128 triggers convert_cache_to_turboquant() and TurboQuantKVCache.__init__ line 136, which calls mx.max(...).item() — a synchronous Metal eval that deadlocks after a lazy TQ load; remove KV quantization flags to use the standard KV cache, which works fine and is fast enough for most cases.
- Metal buffer-cache limit auto heuristic can turn the limit OFF on machines with ample headroom, allowing the prompt cache to grow unboundedly and exhaust memory; fix by passing an explicit --metal-cache-limit-gb 4, with a note that --prefill-step-size 256 pairs with this on 16 GB machines.
- Diagnostic workflow: check logs for "Prompt processing progress" lines; stuck at 0/N means hang in prefill or cache construction; if direct generation with fast=True works but the server still hangs, the issue is in the KV cache path; use faulthandler.dump_traceback_later(30, exit=True) when running direct generation tests.

## Concepts
- TurboQuant-MLX
- Metal buffer cache limit
- KV cache quantization
- QJL correction kernel
- load_turboquant fast=True
- Hermes model serving
- faulthandler traceback
- mlx_lm generate

## Files
- `serve.py`

_Importance: 7 · Confidence: 1_
