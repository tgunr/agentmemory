---
type: FileRead
title: Read tq08.sh serve script for TurboQuant 8B
description: Bash launcher for Qwen3-8B TQ4 on port 8000
resource: agentmemory://observation/obs_mt9xm9xa_44382faf2ae5
tags: ["TurboQuant", "MLX serve", "model serving script", "fileread"]
timestamp: 2026-08-26T10:09:20.057011+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

Read the first 30 lines of the tq08.sh launcher script, which manages serving the Qwen3-8B TQ4 TurboQuant model on port 8000. It supports start/stop/status modes and is designed to coexist with sibling 14B/27B launchers sharing the same port via a switch.

## Facts
- Path: /Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh
- Launches qwen3-8b-tq4 via turboquant_mlx.serve on 127.0.0.1:8000
- Uses python at /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- Flags: --prompt-concurrency 1, --metal-cache-limit-gb 4
- Log path: /Users/davec/Library/Logs/turboquant-8b-serve.log
- Modes: start (default), stop, status; start probes /v1/models
- Intended to share port 8000 with tq14 and tq27 via tq_switch.sh (only one resident at a time on 32GB Mac)

## Concepts
- TurboQuant
- MLX serve
- model serving script

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh`

_Importance: 3 · Confidence: 1_
