---
type: CommandRun
title: Background Qwen3-8B MLX 4-bit quantization conversion
description: Started via turboquant_mlx.convert in background mode
resource: agentmemory://observation/obs_mt951b6h_a484d75b2bbb
tags: ["model quantization", "MLX", "turboquant_mlx", "background process", "commandrun"]
timestamp: 2026-08-25T20:49:12.659409+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Launched an asynchronous model conversion job that quantizes Qwen3-8B to 4-bit MLX format using turboquant_mlx with group size 64. The process runs in the background with output logged to a file and completion notification enabled, returning immediately with PID 70050.

## Facts
- Command runs /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python -m turboquant_mlx.convert --streaming
- Source model: Qwen/Qwen3-8B; output MLX path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Quantization config: --bits 4 --group-size 64
- HF telemetry disabled via HF_HUB_DISABLE_TELEMETRY=1
- Logs redirected to /Users/davec/Library/Logs/tq8-convert.log
- Background process started: PID 70050, session_id proc_07ab87fb615c, exit_code 0
- Workdir: /Users/davec/MCP_Local/turboquant-mlx-work; notify_on_complete: true

## Concepts
- model quantization
- MLX
- turboquant_mlx
- background process

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`
- `/Users/davec/Library/Logs/tq8-convert.log`
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`

_Importance: 5 · Confidence: 1_
