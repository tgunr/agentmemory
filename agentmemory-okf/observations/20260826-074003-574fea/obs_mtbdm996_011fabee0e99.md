---
type: discovery
title: TurboQuant-MLX Serving skill content retrieved
description: skill_view for turboquant-mlx-serving under Hermes
resource: agentmemory://observation/obs_mtbdm996_011fabee0e99
tags: ["TurboQuant-MLX", "MLX model serving", "QJL correction kernel", "TurboQuantKVCache", "KV cache quantization", "Metal buffer cache", "serve.py", "Hermes", "discovery"]
timestamp: 2026-08-27T10:24:59.222874+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

Retrieved the turboquant-mlx-serving skill documentation, which covers troubleshooting TurboQuant-MLX model serving hangs under Hermes. The content details three deadlock/hang patterns (QJL correction kernel, TurboQuantKVCache init, Metal cache limit) with specific code patches and CLI flag fixes, plus a diagnostic workflow for isolating prefill vs KV cache issues.

## Facts
- Skill name: turboquant-mlx-serving; description: TurboQuant-MLX model serving and wiring under Hermes.
- Common hang pattern 1: QJL Correction Kernel Deadlock — serve.py calls load_turboquant() without fast=True; fix is adding fast=True at serve.py line ~444.
- Common hang pattern 2: TurboQuantKVCache.__init__ deadlock — triggered by --kv-k-bits/--kv-v-bits/--kv-min-tokens flags calling mx.max().item(); fix is removing KV quantization flags.
- Common hang pattern 3: Metal Buffer Cache Limit — auto heuristic disables cache limit causing unbounded growth; fix is explicit --metal-cache-limit-gb.
- Diagnostic workflow: check logs for \"Prompt processing progress\" lines, then test direct generation with load_turboquant(model_path, fast=True).
- Referenced files/scripts: serve.py, tq_switch.sh, tqNN.sh, turboquant_mlx/generate.py, turboquant_mlx/serve.py.

## Concepts
- TurboQuant-MLX
- MLX model serving
- QJL correction kernel
- TurboQuantKVCache
- KV cache quantization
- Metal buffer cache
- serve.py
- Hermes

## Files
- `serve.py`
- `tq_switch.sh`
- `tqNN.sh`
- `turboquant_mlx/generate.py`
- `turboquant_mlx/serve.py`

_Importance: 5 · Confidence: 1_
