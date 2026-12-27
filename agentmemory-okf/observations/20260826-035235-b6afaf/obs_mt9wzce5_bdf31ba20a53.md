---
type: FileRead
title: tq08.sh: serve script for TurboQuant Qwen3-8B TQ4 on :8000
description: Bash start/stop/status wrapper launching turboquant_mlx.serve
resource: agentmemory://observation/obs_mt9wzce5_bdf31ba20a53
tags: ["TurboQuant", "MLX serve", "model serving", "port switching", "fileread"]
timestamp: 2026-08-26T09:51:30.171270+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Read a 54-line bash service script that launches the TurboQuant 8B (Qwen3-8B TQ4) model on localhost:8000 using the project venv, with start/stop/status modes and readiness polling. It is one of three mutually exclusive model servers intended to share port 8000 on a 32GB Mac.

## Facts
- File path: /Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh
- Model: Qwen3-8B TQ4 at /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Python: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python running turboquant_mlx.serve
- Port 8000; log at /Users/davec/Library/Logs/turboquant-8b-serve.log
- Start flags: --prompt-concurrency 1, --metal-cache-limit-gb 4; readiness polled up to 90 attempts (2s each)
- Stop uses pkill on serve process patterns for port 8000 / qwen3-8b-tq4, then verifies down
- Designed to share :8000 with tq14/tq27 via switch on a 32GB Mac (one model resident at a time)

## Concepts
- TurboQuant
- MLX serve
- model serving
- port switching

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh`

_Importance: 4 · Confidence: 1_
