---
type: CommandRun
title: Background streaming conversion of Qwen/Qwen3-8B via turboquant_mlx
description: Two MLX model outputs launched in parallel: placeholder and 4-bit quantized (group size 64)
resource: agentmemory://observation/obs_mt950k3y_3ba27ae65fc7
tags: ["turboquant_mlx", "model conversion streaming", "MLX", "quantization 4-bit group size 64", "Hugging Face Hub model download", "background process with completion notification", "commandrun"]
timestamp: 2026-08-25T20:48:37.575997+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Two streaming conversions of Qwen/Qwen3-8B were started in the background using turboquant_mlx to produce MLX-format models: a "trades-placeholder" output with default settings and a 4-bit group-64 quantized ("tq4") output. The notification on completion will signal when they finish, but suppressed stderr means failures may not be reported.

## Facts
- Command run from workdir /Users/davec/MCP_Local/turboquant-mlx-work using venv python /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- First conversion: turboquant_mlx.convert --streaming --hf-path Qwen/Qwen3-8B --mlx-path /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-trades-placeholder, with no --bits/--group-size specified (default quantization settings)
- Second conversion: same model to /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 with --bits 4 --group-size 64
- Background process launched with session_id proc_995fd7c58845, pid 52223, notify_on_complete=true
- Stderr redirected to /dev/null (2>/dev/null), so conversion errors will not be visible in output
- HF_HUB_DISABLE_TELEMETRY=1 exported for the command

## Concepts
- turboquant_mlx
- model conversion streaming
- MLX
- quantization 4-bit group size 64
- Hugging Face Hub model download
- background process with completion notification

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-trades-placeholder`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`

_Importance: 5 · Confidence: 1_
