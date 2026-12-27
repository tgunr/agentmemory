---
type: CommandRun
title: Check TQ4 model files on disk
description: Verifying existence of quantized Qwen3 model weights before loading
resource: agentmemory://observation/obs_mt9xgf1j_87f0483d134d
tags: ["TQ4 quantization", "MLX", "safetensors weights", "model file existence check", "commandrun"]
timestamp: 2026-08-26T10:04:46.754507+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

A filesystem check confirmed that only the 8-bit TQ4-quantized Qwen3 8B weights are present on disk, while the 14B and 27B variants are absent. This limits what quantized models can currently be loaded or served from the local MLX work directory.

## Facts
- 8B model exists: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4/model.safetensors
- 14B model missing: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/model.safetensors not found
- 27B model missing: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64/model.safetensors not found
- Command exited with code 0; check was a simple ls existence test

## Concepts
- TQ4 quantization
- MLX
- safetensors weights
- model file existence check

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4/model.safetensors`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/model.safetensors`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64/model.safetensors`

_Importance: 2 · Confidence: 1_
