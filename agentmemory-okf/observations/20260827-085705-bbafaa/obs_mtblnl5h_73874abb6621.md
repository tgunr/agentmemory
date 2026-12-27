---
type: CommandRun
title: TurboQuant MLX inference process health check on port 8000
description: Verified PID 16636, port 8000 listener, /v1/models, and /v1/chat/completions endpoints
resource: agentmemory://observation/obs_mtblnl5h_73874abb6621
tags: ["MLX model serving", "TurboQuant inference API", "chat/completions endpoint", "process health check", "commandrun"]
timestamp: 2026-08-27T14:09:58.227212+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A health-check command confirmed the TurboQuant MLX serving process (PID 16636) is alive, listening on 127.0.0.1:8000, and serving the /v1/models endpoint. The /v1/chat/completions call succeeded (curl exit 0) but produced no visible output within the first 300 bytes, suggesting an empty or delayed completion response.

## Facts
- PID 16636 is alive running: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python -m turboquant_mlx.serve --model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 --host 127.0.0.1 --port 8000 --metal-cache-limit-gb 4 --prompt-concurrency 1
- Process RSS: 4576 KB, elapsed: 03:06:18
- Port 8000 is listening (PID 16636)
- GET /v1/models responded with JSON model list (ids include mlx-community/Qwen3.5-4B-MLX-4bit and mlx-community/Qwen3.5-9B-4bit)
- POST /v1/chat/completions returned exit code 0 via curl; response body appeared empty after head -c 300

## Concepts
- MLX model serving
- TurboQuant inference API
- chat/completions endpoint
- process health check

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_
