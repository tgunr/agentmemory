---
type: FileRead
title: Read tq_switch.sh model-serving switcher script
description: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
resource: agentmemory://observation/obs_mt9vrr1a_d10d48060b99
tags: ["MLX model serving", "LaunchAgent service management", "bash script orchestration", "memory-constrained LLM deployment", "fileread"]
timestamp: 2026-08-26T09:17:36.281636+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Read the tq_switch.sh shell script, which orchestrates switching TurboQuant-MLX model serving between a 27B and 14B quantized model on a memory-constrained 32 GB Mac. It stops any running serve process via launchctl and pkill, then starts the requested model on port 8000 and waits up to 180 seconds for the /v1/models endpoint to become healthy.

## Facts
- Bash script that flips between 14B and 27B TurboQuant-MLX serve instances on port 8000
- 32 GB Mac cannot hold both ~26 GB (27B) and ~22 GB (14B) models in unified memory simultaneously
- Uses launchctl unload/load on com.turboquant.serve.plist plus pkill to tear down existing serve processes
- Mode 27 loads Qwen3.8-27B-tq4-g64 via LaunchAgent or nohup with KV quantization (8-bit keys, 3-bit values, group size 64)
- Mode 14 loads qwen3-14b-tq4 via nohup with prompt-concurrency 1 and metal-cache-limit-gb 4
- Health-checks http://127.0.0.1:8000/v1/models up to 90 iterations (180 seconds max wait)
- Python venv at /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python; logs to ~/Library/Logs/

## Concepts
- MLX model serving
- LaunchAgent service management
- bash script orchestration
- memory-constrained LLM deployment

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
