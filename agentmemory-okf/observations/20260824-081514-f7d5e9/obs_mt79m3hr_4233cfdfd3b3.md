---
type: FileRead
title: Read TurboQuant serve LaunchAgent plist
description: macOS LaunchAgent configuration for turboquant-serve-vlm
resource: agentmemory://observation/obs_mt79m3hr_4233cfdfd3b3
tags: ["macOS LaunchAgent", "plist configuration", "VLM serving", "turboquant", "fileread"]
timestamp: 2026-08-24T13:21:48.587136+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 3
confidence: 1
---
# Summary

Read the macOS LaunchAgent plist that configures the TurboQuant VLM serving service. The service runs turboquant-serve-vlm with the Qwen3.8-27B model on localhost port 8083, set to launch at load and stay alive, with logs in ~/Library/Logs.

## Facts
- File: /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist (28 lines)
- Label: com.turboquant.serve
- Executable: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/turboquant-serve-vlm
- Model: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- Host: 127.0.0.1, Port: 8083
- RunAtLoad: true, KeepAlive: true
- Logs: /Users/davec/Library/Logs/turboquant-serve.log and .err
- WorkingDirectory: /Users/davec/MCP_Local/turboquant-mlx

## Concepts
- macOS LaunchAgent
- plist configuration
- VLM serving
- turboquant

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`

_Importance: 3 · Confidence: 1_
