---
type: FileRead
title: Read tq_switch.sh model switching script
description: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh (45 lines)
resource: agentmemory://observation/obs_mt79wecq_97cf186ada6e
tags: ["LLM model serving", "launchd LaunchAgent", "unified memory constraint", "health check polling", "tq_switch.sh", "fileread"]
timestamp: 2026-08-24T13:29:49.225718+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

Read the tq_switch.sh shell script that manages switching between two TurboQuant-MLX model servers on a memory-constrained Mac. The script tears down any running serve processes, then launches either the 27B model via LaunchAgent or the 14B model via nohup, waiting up to 3 minutes for the /v1/models health endpoint to respond before exiting.

## Facts
- Script flips between Qwen3.8-27B on port 8083 and Qwen2.5-14B-Instruct on port 8080
- 32 GB Mac cannot hold both ~26 GB (27B) and ~22 GB (14B) models in unified memory simultaneously
- Usage: tq_switch.sh 14 stops 27B and starts 14B; tq_switch.sh 27 stops 14B and starts 27B
- Uses launchctl unload/load on LaunchAgent com.turboquant.serve.plist for 27B with KeepAlive
- Falls back to nohup python -m turboquant_mlx.serve_vlm if launchctl load fails
- Polls /v1/models endpoint for up to 180 seconds (90 iterations x 2s sleep) to confirm server is up

## Concepts
- LLM model serving
- launchd LaunchAgent
- unified memory constraint
- health check polling
- tq_switch.sh

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
