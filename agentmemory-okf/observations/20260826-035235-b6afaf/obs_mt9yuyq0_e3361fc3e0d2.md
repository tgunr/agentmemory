---
type: FileRead
title: Read tq_switch.sh model switcher script
description: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
resource: agentmemory://observation/obs_mt9yuyq0_e3361fc3e0d2
tags: ["shell script model switching", "turboquant_mlx.serve", "LaunchAgent com.turboquant.serve.plist", "MLX Apple Silicon inference", "port 8000 model serving", "fileread"]
timestamp: 2026-08-26T10:44:05.060327+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Read the tq_switch.sh shell script that manages switching between three quantized Qwen3 model sizes (8B, 14B, 27B) on a single port (:8000). The script tears down any running instance before starting the requested model, uses a LaunchAgent for the 27B model with a direct fallback, and waits up to three minutes for the health endpoint to respond. This is the central orchestration script for local TurboQuant-MLX model serving.

## Facts
- Script switches between 8B, 14B, and 27B TurboQuant models, all serving on port 8000
- Only one model runs at a time due to 32 GB unified memory constraint
- Modes: 8 (qwen3-8b-tq4), 14 (qwen3-14b-tq4), 27 (Qwen3.8-27B-tq4-g64), stop (tear down all)
- Python venv at /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- LaunchAgent plist at /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist for 27B keep-alive
- tear_down() unloads LaunchAgent and pkill's turboquant_mlx.serve and turboquant-serve-vlm
- 27B mode prefers LaunchAgent, falls back to turboquant_mlx.serve_vlm with KV quantization flags
- Script polls /v1/models for up to 180 seconds (90 x 2s) to confirm model is ready
- Logs written to /Users/davec/Library/Logs/turboquant-{8b,14b,serve}.log

## Concepts
- shell script model switching
- turboquant_mlx.serve
- LaunchAgent com.turboquant.serve.plist
- MLX Apple Silicon inference
- port 8000 model serving

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
