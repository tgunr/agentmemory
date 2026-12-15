---
type: file_write
title: Create TurboQuant-MLX switching script
description: Unified model management for 8B, 14B, and 27B models on macOS
resource: agentmemory://observation/obs_mt9vsr3a_81046bdfc7c3
tags: ["MLX model serving", "unified memory management", "bash orchestration", "LaunchAgent", "KV quantization", "file_write"]
timestamp: 2026-08-26T09:18:23.011547+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 6
confidence: 1
---
# Summary

Created a bash script `tq_switch.sh` to manage memory-intensive MLX model serving on a 32GB Mac. The script allows quick switching between different model sizes to avoid OOM by ensuring only one model serves at a time.

## Facts
- Script handles switching between Qwen3 8B, 14B, and 27B models on port 8000.
- Uses a tear_down function to kill existing processes and unload LaunchAgents to manage unified memory constraints.
- The 27B model utilizes a LaunchAgent (com.turboquant.serve.plist) or direct launch with specialized KV quantization parameters.
- Logs are directed to /Users/davec/Library/Logs/.

## Concepts
- MLX model serving
- unified memory management
- bash orchestration
- LaunchAgent
- KV quantization

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 6 · Confidence: 1_
