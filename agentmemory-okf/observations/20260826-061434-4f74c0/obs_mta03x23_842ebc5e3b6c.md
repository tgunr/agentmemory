---
type: FileRead
title: Read turboquant current model config
description: Path mapping file for local MLX model
resource: agentmemory://observation/obs_mta03x23_842ebc5e3b6c
tags: ["MLX model configuration", "Qwen3-8B quantization", "モデルパス設定", "fileread"]
timestamp: 2026-08-26T11:19:02.424566+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 3
confidence: 1
---
# Summary

Read the turboquant current model configuration file, which stores a path reference to a locally quantized Qwen3-8B MLX model under the user's MCP_Local workspace. This indicates the active model being used by the turboquant system.

## Facts
- File path: /Users/davec/.hermes/turboquant-current-model
- Line 1 maps to model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- File size: 56 bytes, 1 line of content plus trailing marker

## Concepts
- MLX model configuration
- Qwen3-8B quantization
- モデルパス設定

## Files
- `/Users/davec/.hermes/turboquant-current-model`

_Importance: 3 · Confidence: 1_
