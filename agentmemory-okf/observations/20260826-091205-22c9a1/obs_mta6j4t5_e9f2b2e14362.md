---
type: FileRead
title: TurboQuant MLX model switch script
description: Read /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
resource: agentmemory://observation/obs_mta6j4t5_e9f2b2e14362
tags: ["TurboQuant MLX", "launchd service management", "model switching", "Qwen3 TQ4 quantized models", "unified memory constraints", "fileread"]
timestamp: 2026-08-26T14:18:50.006908+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 6
confidence: 1
---
# Summary

The script reads the selected model key, resolves its path, tears down any running TurboQuant server, records the active model, and restarts it through launchd or a nohup fallback. It is important because it enforces single-model operation on a 32 GB Mac and provides a reliable stop and switch workflow.

## Facts
- Script is /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh and uses bash with set -u.
- It switches TurboQuant MLX models 8B, 14B, and 27B on port 8000, running one at a time because a 32 GB Mac cannot hold all in unified memory.
- The 8B model path is /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4; 14B is /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4; 27B is /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64.
- It uses venv python /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python and launchd plist /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist; writes current model to /Users/davec/.hermes/turboquant-current-model.
- turboquant_mlx.serve serves 8B and 14B; turboquant_mlx.serve_vlm serves 27B; stop kills serves and unloads the launchd plist so it cannot respawn.
- tear_down runs launchctl unload, pkill -f turboquant_mlx.serve, pkill -f turboquant-serve-vlm, then sleeps 4; launchctl over SSH may error so direct pkill is also used.
- Switching tears down, writes the model path to the marker, loads the launchd plist, and falls back to nohup /Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh with logs at /Users/davec/Library/Logs/turboquant-serve.log.
- The plist is model-agnostic and used with KeepAlive to keep the selected server up; MODE defaults to 27 when no argument is provided.
- Startup waits up to 90 attempts with 2-second sleeps by polling http://127.0.0.1:8000/v1/models, then reports success or FAILED to bring up TurboQuant mode on :8000.
- Usage is tq_switch.sh 8, 14, 27, or stop; stop removes the marker after verifying the port is no longer responding and exits nonzero if a serve is still up.

## Concepts
- TurboQuant MLX
- launchd service management
- model switching
- Qwen3 TQ4 quantized models
- unified memory constraints

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 6 · Confidence: 1_
