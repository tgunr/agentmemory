---
type: CommandRun
title: Inspect turboquant-mlx-work directory and tq_switch.sh
description: Listed work directory contents, viewed model switch script, attempted file search
resource: agentmemory://observation/obs_mt930ni4_c40aa2f97f74
tags: ["model switching script", "LaunchAgent KeepAlive", "TurboQuant-MLX serve", "sed command error", "commandrun"]
timestamp: 2026-08-25T19:52:42.745713+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Inspected the turboquant-mlx-work directory and read tq_switch.sh, which manages switching between 14B and 27B TurboQuant-MLX models on a 32 GB Mac where both cannot fit in unified memory simultaneously. The script tears down existing processes via launchctl unload and pkill, then starts the selected model and polls /v1/models for up to 180 seconds. A subsequent find/sed command failed due to a sed delimiter escaping issue.

## Facts
- Directory /Users/davec/MCP_Local/turboquant-mlx-work/ contains benchmark/, evaluate_local.py, llama-3.2-1b-tq3/, qwen3-14b-tq4/, push_tq_cmds.py, tq_switch.sh, wire_profiles.py, and backup files
- tq_switch.sh flips between 27B TQ4 (LaunchAgent, serve_vlm) and 14B TQ4 (direct nohup, serve) on port 8000
- 27B model path: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64; 14B model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- LaunchAgent plist: /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist with KeepAlive, requiring unload before pkill
- Venv Python: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- Sed find command failed with "bad flag in substitute command: '#'" due to delimiter escaping issue

## Concepts
- model switching script
- LaunchAgent KeepAlive
- TurboQuant-MLX serve
- sed command error

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
