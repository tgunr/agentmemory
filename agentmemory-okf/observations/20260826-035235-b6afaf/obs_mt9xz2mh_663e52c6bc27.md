---
type: CommandRun
title: Test tq_switch.sh model switching 27B then 8B
description: Terminal test of TurboQuant model switch script on port 8000
resource: agentmemory://observation/obs_mt9xz2mh_663e52c6bc27
tags: ["model switching", "TurboQuant MLX LLM serving", "tq_switch.sh", "commandrun"]
timestamp: 2026-08-26T10:19:17.119625+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Executed a terminal sequence testing the tq_switch.sh script: it switched the TurboQuant inference server on port 8000 to the 27B Qwen3.8-27B-tq4-g64 model, verified the model appeared in the /v1/models endpoint, confirmed the serving PID, then switched back to 8B and checked final state. Output was truncated in the middle.

## Facts
- Ran bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 27, which reported "TurboQuant 27 up on :8000 (/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64)"
- GET /v1/models on :8000 listed mlx-community/Qwen3.5-9B-4bit, mlx-community/Qwen3.5-4B-MLX-4bit, BAAI/bge-small-en-v1.5, and /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- PID 26612 was serving via /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python3 ... turboquant-serve-vlm --model /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 --host 127.0.0.1 --port 8000
- Script was then invoked with 8 to switch back to the 8B model

## Concepts
- model switching
- TurboQuant MLX LLM serving
- tq_switch.sh

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 5 · Confidence: 1_
