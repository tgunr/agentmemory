---
type: FileRead
title: Read turboquant-mlx-serving skill: Hermes TurboQuant-MLX serving hang patterns
description: Skill doc covers QJL kernel deadlock, KV cache deadlock, and Metal buffer cache limit fixes
resource: agentmemory://observation/obs_mt9zejus_6732c7bc7e74
tags: ["TurboQuant-MLX", "model serving", "QJL correction kernel deadlock", "Metal deadlock", "KV cache quantization", "Metal buffer cache limit", "lazy model loading", "Hermes profile wiring", "fileread"]
timestamp: 2026-08-26T10:59:18.913454+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 6
confidence: 1
---
# Summary

Retrieved the "turboquant-mlx-serving" skill document describing Hermes TurboQuant-MLX model serving and three documented hang patterns: the QJL correction kernel deadlock (fixed by fast=True in serve.py), the TurboQuantKVCache.__init__ deadlock (fixed by dropping KV quantization flags), and unbounded Metal buffer cache (fixed with an explicit --metal-cache-limit-gb). It also defines a diagnostic workflow starting from log inspection of "Prompt processing progress" followed by direct-generation testing.

## Facts
- Skill "turboquant-mlx-serving" covers installing/extending TurboQuant-MLX quantized model serving under Hermes: adding a new /tqNN model, wiring across profiles, or consolidating multiple models onto one port.
- Out of scope: HuggingFace model search, Turbolift, generic MLX models, non-TurboQuant quantization.
- Relevant files/trees: turboquant-mlx tree, tq_switch.sh, tqNN.sh scripts, serve.py.
- Hang pattern 1 (QJL correction kernel deadlock): server accepts requests but never generates tokens; log shows "Prompt processing progress: 0/N" or no progress line. Root cause: serve.py calls load_turboquant(model_path, lazy=lazy) without fast=True; QJL (quantized rotation) correction kernel deadlocks on some architectures (e.g. Qwen3-14B TQ4). Fix: patch serve.py ~line 444 to load_turboquant(model_path, lazy=lazy, fast=True).
- Verification for fix 1: run direct generation via turboquant-mlx ./.venv/bin/python importing load_turboquant and mlx_lm.generate with fast=True, prompt 'Hi', max_tokens=10.
- Hang pattern 2 (TurboQuantKVCache.__init__ deadlock): server hangs before any tokens processed, no "Prompt processing" line; direct generation with fast=True works. Cause: flags --kv-k-bits 8 --kv-v-bits 3 --kv-min-tokens 128 trigger convert_cache_to_turboquant() -> TurboQuantKVCache.__init__ line 136 calling mx.max(...).item(), a synchronous Metal eval that deadlocks when device state is bad from lazy TQ load. Fix: remove KV quantization flags from launch command.
- Working launch command keeps --prompt-concurrency 1 --metal-cache-limit-gb 4; standard non-quantized KV cache is fast enough for most use cases.
- Hang pattern 3 (Metal buffer cache limit): server starts but generation is slow or hangs on long prompts; log shows "Metal buffer-cache limit: off — ample headroom". Root cause: auto heuristic turns Metal cache limit off, prompt cache grows unboundedly and exhausts memory. Fix: pass explicit --metal-cache-limit-gb 4.
- Log hint recommends pairing with --prefill-step-size 256 on 16 GB machines.
- Diagnostic workflow: (1) check log for "Prompt processing progress" lines — stuck at 0/N means hang in prefill or cache construction; (2) test direct generation with same model path using faulthandler.dump_traceback_later(30, exit=True) and load_turboquant(..., fast=True).

## Concepts
- TurboQuant-MLX
- model serving
- QJL correction kernel deadlock
- Metal deadlock
- KV cache quantization
- Metal buffer cache limit
- lazy model loading
- Hermes profile wiring
- hang diagnostics

## Files
- `serve.py`
- `tq_switch.sh`
- `tqNN.sh`

_Importance: 6 · Confidence: 1_
