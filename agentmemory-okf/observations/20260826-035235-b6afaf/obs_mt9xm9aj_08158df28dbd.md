---
type: FileRead
title: Read tq_switch.sh (TurboQuant-MLX model switcher)
description: Unified switch script for 8B/14B/27B TQ4 models on port 8000
resource: agentmemory://observation/obs_mt9xm9aj_08158df28dbd
tags: ["model switching", "LaunchAgent", "unified memory constraint", "TurboQuant-MLX", "fileread"]
timestamp: 2026-08-26T10:09:19.240968+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Read the first 30 lines of tq_switch.sh, a bash script that switches between 8B/14B/27B TurboQuant-MLX models on port 8000. It tears down all serves before starting a new model, with a dedicated stop mode and LaunchAgent handling for the 27B variant.

## Facts
- File: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh (84 lines, truncated at 30)
- Modes: 8, 14, 27, stop — only one model runs at a time on :8000
- 32 GB Mac unified memory cannot hold 8B+14B+27B simultaneously
- 8B/14B use turboquant_mlx.serve; 27B uses LaunchAgent KeepAlive or direct
- VENV=/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- LaunchAgent plist: /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist
- tear_down() unloads plist, pkill turboquant_mlx.serve and turboquant-serve-vlm, sleeps 4s
- stop mode verifies port 8000 is down after teardown

## Concepts
- model switching
- LaunchAgent
- unified memory constraint
- TurboQuant-MLX

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
