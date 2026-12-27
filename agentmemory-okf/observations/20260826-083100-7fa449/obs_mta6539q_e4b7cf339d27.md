---
type: CommandRun
title: Local MLX model server /v1/models and chat completion test
description: Queried http://127.0.0.1:8000/v1/models and tested generation with first model
resource: agentmemory://observation/obs_mta6539q_e4b7cf339d27
tags: ["MLX local LLM inference", "OpenAI-compatible API", "chat completions", "ローカルLLM推論", "commandrun"]
timestamp: 2026-08-26T14:07:54.827416+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

Ran a curl against a local OpenAI-compatible MLX model server to list available models, then extracted the first model ID (mlx-community/Qwen3.5-9B-4bit) and sent a chat completion with max_tokens=1. The server responded with a completion indicating the model was thinking but hit the length limit. Confirms the local MLX inference API is operational on macOS.

## Facts
- Server returned 3 models: mlx-community/Qwen3.5-9B-4bit, mlx-community/Qwen3.5-4B-MLX-4bit, /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- First model ID used for chat completion: mlx-community/Qwen3.5-9B-4bit
- Chat completion response: id chatcmpl-759598eb-bf91-47a0-b3de-2c94144acaf5, finish_reason length, reasoning Thinking, completion_tokens 1, total_tokens 12
- Server system fingerprint: 0.31.3-0.32.0-macOS-27.0-arm64-arm-64bit-Mach-O-applegpu_g16g
- Command required user approval due to HIGH security scan on pipe to python3 interpreter

## Concepts
- MLX local LLM inference
- OpenAI-compatible API
- chat completions
- ローカルLLM推論

## Files
- `http://127.0.0.1:8000/v1/models`
- `http://127.0.0.1:8000/v1/chat/completions`

_Importance: 5 · Confidence: 1_
