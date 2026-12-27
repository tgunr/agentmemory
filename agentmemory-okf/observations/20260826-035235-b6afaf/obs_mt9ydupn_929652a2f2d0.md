---
type: CommandRun
title: Port 8000 model census and LaunchAgent inspection
description: State check of turboquant MLX serving on macOS
resource: agentmemory://observation/obs_mt9ydupn_929652a2f2d0
tags: ["MLX model serving", "turboquant_mlx", "LaunchAgent", "v1/models API", "commandrun"]
timestamp: 2026-08-26T10:30:46.706942+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A state-check command polled the local inference server on port 8000, listed running turboquant processes, and printed the LaunchAgent plist. The live server serves three models including local qwen3-8b-tq4, while the LaunchAgent is configured to launch a different 27B model on the same port, showing a mismatch between plist configuration and the running server.

## Facts
- curl to http://127.0.0.1:8000/v1/models returned 3 models: mlx-community/Qwen3.5-9B-4bit, mlx-community/Qwen3.5-4B-MLX-4bit, and /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Active process PID 30650 runs /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python -m turboquant_mlx.serve --model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 --host 127.0.0.1 --port 8000 --prompt-concurrency 1 --metal-cache-limit-gb 4
- ss command unavailable; no socket state captured for port 8000
- LaunchAgent plist at /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist configures turboquant-serve-vlm for model /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 on port 8000 with RunAtLoad and KeepAlive

## Concepts
- MLX model serving
- turboquant_mlx
- LaunchAgent
- v1/models API

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`
- `/Users/davec/MCP_Local/turboquant-mlx`

_Importance: 4 · Confidence: 1_
