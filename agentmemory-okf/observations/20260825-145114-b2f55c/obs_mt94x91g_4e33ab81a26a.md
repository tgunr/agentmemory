---
type: CommandRun
title: Qwen3-8B converted to MLX 4-bit quantized format
description: turboquant_mlx.convert_streaming completed successfully with EXIT=0
resource: agentmemory://observation/obs_mt94x91g_4e33ab81a26a
tags: ["model quantization", "MLX", "Qwen3", "turboquant", "4-bit quantization", "group size", "commandrun"]
timestamp: 2026-08-25T20:46:03.264271+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A Qwen/Qwen3-8B model was converted from HuggingFace format to MLX 4-bit quantized format using turboquant_mlx.convert_streaming with a group size of 64. The conversion completed successfully (EXIT=0) and output was logged to /tmp/tq8_conv.log, which appeared empty beyond the header. This produces a quantized model artifact at /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4.

## Facts
- Ran turboquant_mlx.convert_streaming with --hf-path Qwen/Qwen3-8B --mlx-path /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 --bits 4 --group-size 64
- Python interpreter: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- Working directory: /Users/davec/MCP_Local/turboquant-mlx-work
- HF_HUB_DISABLE_TELEMETRY=1 was set before execution
- Exit code: 0 (success); output redirected to /tmp/tq8_conv.log

## Concepts
- model quantization
- MLX
- Qwen3
- turboquant
- 4-bit quantization
- group size

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`
- `/tmp/tq8_conv.log`

_Importance: 5 · Confidence: 1_
