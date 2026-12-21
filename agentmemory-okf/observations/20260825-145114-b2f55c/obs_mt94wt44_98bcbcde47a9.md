---
type: file_write
title: Created tq08.sh to serve Qwen3-8B TQ4 on port 8008
description: Standalone TurboQuant 8B server helper alongside the mutually exclusive 14B/27B pair on :8000
resource: agentmemory://observation/obs_mt94wt44_98bcbcde47a9
tags: ["bash script lifecycle management", "TurboQuant MLX model serving", "quantized LLM server", "port and readiness probing", "file_write"]
timestamp: 2026-08-25T20:45:42.623919+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A new bash helper was created to stand up a quantized Qwen3-8B TurboQuant MLX server on its own port. It provides lifecycle control and readiness probing, and is designed to coexist with the existing large-model switching setup on port 8000.

## Facts
- Created /Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh (1724 bytes) with start, stop, and status subcommands.
- Start launches /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python -m turboquant_mlx.serve with model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 on 127.0.0.1:8008 using nohup.
- Serve flags include --prompt-concurrency 1 and --metal-cache-limit-gb 4; logs go to /Users/davec/Library/Logs/turboquant-8b-serve.log.
- Start probes http://127.0.0.1:8008/v1/models and waits up to 180 seconds in 2-second intervals, exiting nonzero if the server does not come up.
- Stop uses pkill patterns for turboquant_mlx.serve with --port 8008 and qwen3-8b-tq4, then verifies the port is no longer responding.
- The script is intended to run alongside the mutually exclusive 14B/27B pair on :8000 managed by tq_switch.sh so the 8B model can be active simultaneously.

## Concepts
- bash script lifecycle management
- TurboQuant MLX model serving
- quantized LLM server
- port and readiness probing

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh`

_Importance: 5 · Confidence: 1_
