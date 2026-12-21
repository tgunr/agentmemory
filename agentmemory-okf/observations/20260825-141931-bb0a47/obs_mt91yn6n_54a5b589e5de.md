---
type: FileRead
title: tq_switch.sh model-serving toggle script
description: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
resource: agentmemory://observation/obs_mt91yn6n_54a5b589e5de
tags: ["LLM model serving", "launchctl LaunchAgent", "Bash infrastructure script", "TurboQuant-MLX", "fileread"]
timestamp: 2026-08-25T19:23:09.405575+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 5
confidence: 1
---
# Summary

Read a shell script that manages switching between two large language model servers on a memory-constrained Mac. It stops whichever model is running, starts the requested one (14B on :8080 or 27B on :8083), and waits for the HTTP /v1/models endpoint to become healthy before exiting.

## Facts
- Bash script that flips between a 14B Qwen2.5 model on port 8080 and a 27B Qwen3.8 model on port 8083
- Designed for a 32 GB Mac that cannot hold both ~26 GB and ~22 GB models in unified memory simultaneously
- 27B mode uses launchctl LaunchAgent (com.turboquant.serve.plist) with KeepAlive fallback; 14B mode uses nohup direct launch
- Teardown uses launchctl unload plus pkill for turboquant_mlx.serve and turboquant-serve-vlm, then sleeps 4 seconds
- Health check polls http://127.0.0.1:$PORT/v1/models for up to 90 iterations of 2 seconds each
- Logs written to /Users/davec/Library/Logs/turboquant-serve.log and turboquant-14b-serve.log
- Default MODE is 27 when no argument provided

## Concepts
- LLM model serving
- launchctl LaunchAgent
- Bash infrastructure script
- TurboQuant-MLX

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
