---
type: CommandRun
title: MLX server health check on ports 8000 and 8008
description: Verified serving process and model file presence for qwen3-8b-tq4
resource: agentmemory://observation/obs_mt9vmepk_b34dbebefa54
tags: ["MLX inference server", "HTTP health check", "model serving", "turboquant_mlx.serve", "commandrun"]
timestamp: 2026-08-26T09:13:27.029599+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A terminal command checked the availability of two local MLX inference endpoints and confirmed the serving process and model file. Port 8000 is healthy (HTTP 200) with an active Qwen3-8B-tq4 server, while port 8008 is not responding. The model.safetensors file is present at the expected path.

## Facts
- Port 8000 /v1/models returns HTTP 200
- Port 8008 /v1/models returns 000 (unreachable)
- Process PID 91807 running: python -m turboquant_mlx.serve --model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 --host 127.0.0.1 --port 8000 --prompt-concurrency 1 --metal-cache-limit-gb 4
- Model file /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4/model.safetensors exists on disk

## Concepts
- MLX inference server
- HTTP health check
- model serving
- turboquant_mlx.serve

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4/model.safetensors`

_Importance: 4 · Confidence: 1_
