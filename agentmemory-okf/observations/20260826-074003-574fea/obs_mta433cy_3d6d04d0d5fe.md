---
type: FileRead
title: Read tq_switch.sh model switching script
description: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
resource: agentmemory://observation/obs_mta433cy_3d6d04d0d5fe
tags: ["shell script model switching", "launchd KeepAlive plist", "LLM model serving", "TurboQuant MLX", "unified memory constraint", "fileread"]
timestamp: 2026-08-26T13:10:22.358889+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

Read the tq_switch.sh script which manages switching between three TurboQuant-MLX model sizes (8B, 14B, 27B) on a single port. The script tears down any running serve, loads a launchd plist (or falls back to nohup), and polls the /v1/models endpoint to confirm the new model is up. A stop mode unloads the plist and kills all serves to free RAM.

## Facts
- Script switches between Qwen3 8B, 14B, and 27B TurboQuant-MLX models, all served on port 8000
- Only one model runs at a time due to 32 GB unified memory constraint; tear_down kills existing serves before switching
- Supported modes: 8, 14, 27, stop; default mode is 27
- 8B and 14B use turboquant_mlx.serve; 27B uses turboquant_mlx.serve_vlm
- Launchd plist at /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist with KeepAlive; fallback to nohup turboquant-serve.sh
- Current model marker written to /Users/davec/.hermes/turboquant-current-model
- Poll loop waits up to 90 iterations (2s each) for http://127.0.0.1:8000/v1/models to respond
- Model paths: 8->/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4, 14->.../qwen3-14b-tq4, 27->/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- VENV python: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python

## Concepts
- shell script model switching
- launchd KeepAlive plist
- LLM model serving
- TurboQuant MLX
- unified memory constraint

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
