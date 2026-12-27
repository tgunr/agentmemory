---
type: CommandRun
title: Check MLX serving ports and processes
description: Verified /v1/models endpoints on ports 8000, 8008, 8080 and listed serving processes
resource: agentmemory://observation/obs_mt9ux135_03d34db02dfa
tags: ["MLX model serving", "turboquant_mlx.serve", "HTTP health check", "v1/models API", "commandrun"]
timestamp: 2026-08-26T08:53:42.974661+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to probe local inference endpoints and identify active serving processes. All three configured ports (8000, 8008, 8080) responded successfully with model lists, confirming multiple MLX model servers are running. A dedicated turboquant_mlx.serve process on port 8008 is actively hosting the qwen3-8b-tq4 model with constrained cache and concurrency settings.

## Facts
- Ports 8000, 8008, and 8080 all return HTTP 200 for GET /v1/models
- Three models are served: mlx-community/Qwen3.5-9B-4bit, mlx-community/Qwen3.5-4B-MLX-4bit, and /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Process 66925 runs turboquant_mlx.serve on port 8008 with --prompt-concurrency 1 --metal-cache-limit-gb 4
- SSH tunnel process 56678 connects to 192.168.88.7 and executes the same port-check command remotely

## Concepts
- MLX model serving
- turboquant_mlx.serve
- HTTP health check
- v1/models API

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_
