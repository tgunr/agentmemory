---
type: CommandRun
title: Verify API health and available models
description: Testing local server endpoints via curl
resource: agentmemory://observation/obs_mtbenbf8_906cb785b411
tags: ["health check", "LLM inference API", "MLX quantization", "Qwen3.5", "commandrun"]
timestamp: 2026-08-27T10:53:48.256059+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 3
confidence: 1
---
# Summary

The user executed curl commands to verify the API service status and inspect the model registry. The service is healthy and contains several Qwen3.5 MLX quantized models.

## Facts
- The /health endpoint returned status: ok
- Available models: mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, and a local path /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Server is running on http://127.0.0.1:8000

## Concepts
- health check
- LLM inference API
- MLX quantization
- Qwen3.5

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 3 · Confidence: 1_
