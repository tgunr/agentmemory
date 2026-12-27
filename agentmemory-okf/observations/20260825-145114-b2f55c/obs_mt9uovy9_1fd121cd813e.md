---
type: CommandRun
title: Health check shows model server running on port 8008 only
description: Checked ports 8080/8008 and pgrep for turboquant_mlx.serve processes
resource: agentmemory://observation/obs_mt9uovy9_1fd121cd813e
tags: ["MLX model serving", "turboquant_mlx.serve", "HTTP health check", "commandrun"]
timestamp: 2026-08-26T08:47:23.070160+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A terminal health check verified two local endpoints and running serve processes. Port 8080 is down (000) while port 8008 is healthy (200). A single turboquant_mlx.serve process (PID 66925) is actively serving the qwen3-8b-tq4 MLX model on localhost port 8008.

## Facts
- Port 8080 returned HTTP 000 (not responding)
- Port 8008 returned HTTP 200 on /v1/models
- One turboquant_mlx.serve process running: PID 66925
- Serving model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 on 127.0.0.1:8008
- Command exit code was 0

## Concepts
- MLX model serving
- turboquant_mlx.serve
- HTTP health check

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_
