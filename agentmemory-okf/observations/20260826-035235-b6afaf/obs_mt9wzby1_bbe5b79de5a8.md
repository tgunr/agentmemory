---
type: FileRead
title: Read tq_switch.sh model-switching script
description: Bash script to stop/start TurboQuant MLX serves for 8B/14B/27B models
resource: agentmemory://observation/obs_mt9wzby1_bbe5b79de5a8
tags: ["model switching", "LaunchAgent", "TurboQuant MLX serve", "KV cache quantization", "fileread"]
timestamp: 2026-08-26T09:51:29.591361+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Read the tq_switch.sh control script used to switch between TurboQuant MLX model serves (8B/14B/27B) on port 8000. It tears down existing processes, launches the requested model with model-specific flags, and polls /v1/models for readiness.

## Facts
- Script path: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Accepts modes: 8, 14, 27 (default), stop
- VENV python at /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python; LaunchAgent plist at /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist
- tear_down unloads LaunchAgent, pkills turboquant_mlx.serve and turboquant-serve-vlm, sleeps 4s
- Mode 8: serves qwen3-8b-tq4 via turboquant_mlx.serve on port 8000, prompt-concurrency 1, metal-cache-limit-gb 4
- Mode 14: serves qwen3-14b-tq4 with same flags on port 8000
- Mode 27: serves Qwen3.8-27B-tq4-g64 via turboquant_mlx.serve_vlm with kv-key-bits 8, kv-value-bits 3, quantized-kv-start 128, kv-group-size 64, prefers LaunchAgent load
- Stop mode verifies port 8000 is down via /v1/models; switch waits up to 180s for readiness
- Logs written to ~/Library/Logs/turboquant-{8b,14b}-serve.log and turboquant-serve.log

## Concepts
- model switching
- LaunchAgent
- TurboQuant MLX serve
- KV cache quantization

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
