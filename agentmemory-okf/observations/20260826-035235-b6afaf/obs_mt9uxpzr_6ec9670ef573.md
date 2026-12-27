---
type: FileRead
title: Read TurboQuant 8B serve script tq08.sh
description: Path: /Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh
resource: agentmemory://observation/obs_mt9uxpzr_6ec9670ef573
tags: ["bash script", "MLX model serving", "TurboQuant", "port management", "qwen3-8b-tq4", "fileread"]
timestamp: 2026-08-26T08:54:15.251975+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Read the tq08.sh bash script which starts, stops, and checks status of the TurboQuant 8B model server on port 8008. It is designed to coexist with the larger 14B/27B models on port 8000. The script uses nohup to launch the MLX serve module in the background and polls /v1/models for readiness.

## Facts
- Script manages Qwen3-8B TQ4 standalone serve on port 8008
- Runs alongside mutually-exclusive 14B/27B pair on port 8000 via tq_switch.sh
- Supports start, stop, and status subcommands
- Uses venv python at /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- Model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Log file: /Users/davec/Library/Logs/turboquant-8b-serve.log
- Launch args: --prompt-concurrency 1 --metal-cache-limit-gb 4
- File is 53 lines, 1724 bytes, not truncated

## Concepts
- bash script
- MLX model serving
- TurboQuant
- port management
- qwen3-8b-tq4

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh`

_Importance: 4 · Confidence: 1_
