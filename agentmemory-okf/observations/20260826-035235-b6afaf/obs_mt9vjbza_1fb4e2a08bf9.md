---
type: CommandRun
title: Attempted to start tq08 serve on port 8000; failed with permission denied
description: Port 8000 was empty; existing turboquant_mlx.serve is running on port 8008 instead
resource: agentmemory://observation/obs_mt9vjbza_1fb4e2a08bf9
tags: ["LLM model serving", "turboquant_mlx.serve", "port 8000 vs 8008", "qwen3-8b-tq4 model", "MLX (Apple Silicon)", "commandrun"]
timestamp: 2026-08-26T09:11:03.522738+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

The agent checked whether anything was serving on port 8000, found nothing (HTTP 000), then attempted to start the tq08 serve script which failed due to missing execute permissions. Port 8000 remains unserved. A separate turboquant_mlx.serve process is already running on port 8008 with the qwen3-8b-tq4 model, suggesting the intended serve may already be active but on the wrong port.

## Facts
- curl to http://127.0.0.1:8000/v1/models returned HTTP 000 (nothing serving)
- /Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh start failed: Permission denied
- curl to port 8000 returned empty body
- pgrep found PID 66925 running: python -m turboquant_mlx.serve --model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 --host 127.0.0.1 --port 8008 --prompt-concurrency 1 --metal-cache-limit-gb 4
- Python interpreter: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python

## Concepts
- LLM model serving
- turboquant_mlx.serve
- port 8000 vs 8008
- qwen3-8b-tq4 model
- MLX (Apple Silicon)

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh`
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_
