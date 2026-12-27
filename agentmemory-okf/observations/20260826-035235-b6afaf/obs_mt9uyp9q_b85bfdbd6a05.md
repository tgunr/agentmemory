---
type: file_write
title: Created tq08.sh model serving script
description: Bash script to start/stop/status qwen3-8b-tq4 on port 8000 via turboquant_mlx.serve
resource: agentmemory://observation/obs_mt9uyp9q_b85bfdbd6a05
tags: ["bash script", "MLX model serving", "turboquant_mlx", "qwen3-8b-tq4", "process management", "ポート共有", "file_write"]
timestamp: 2026-08-26T08:55:00.972801+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A shell script was written to manage the TurboQuant 8B (qwen3-8b-tq4) MLX model server on localhost:8000. It provides start/stop/status operations, uses nohup with venv python, and is designed to coexist with 14B and 27B variants on a memory-constrained Mac by sharing a single port.

## Facts
- Wrote /Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh (1735 bytes)
- Script manages qwen3-8b-tq4 model on :8000 using /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python -m turboquant_mlx.serve
- Supports start, stop, and status subcommands; start polls /v1/models for up to 90 iterations (180s timeout)
- Serve flags: --host 127.0.0.1 --port 8000 --prompt-concurrency 1 --metal-cache-limit-gb 4
- Logs to /Users/davec/Library/Logs/turboquant-8b-serve.log; stop uses pkill on turboquant_mlx.serve patterns
- Intended to share :8000 with tq14/tq27 via tq_switch.sh so only one of 8B/14B/27B is resident on a 32GB Mac
- Write result: dirs_created=true, verified=true, lint skipped (no linter for .sh)

## Concepts
- bash script
- MLX model serving
- turboquant_mlx
- qwen3-8b-tq4
- process management
- ポート共有

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh`

_Importance: 5 · Confidence: 1_
