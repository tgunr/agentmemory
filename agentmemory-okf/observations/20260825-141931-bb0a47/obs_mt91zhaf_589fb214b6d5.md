---
type: FileRead
title: Read turboquant-serve LaunchAgent plist
description: macOS LaunchAgent configuration for turboquant VLM server
resource: agentmemory://observation/obs_mt91zhaf_589fb214b6d5
tags: ["macOS LaunchAgent", "plist configuration", "VLM server", "MLX model serving", "fileread"]
timestamp: 2026-08-25T19:23:48.421784+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 4
confidence: 1
---
# Summary

Read a macOS LaunchAgent plist that configures the turboquant-serve VLM server to auto-start at load and stay alive, running Qwen3.8-27B-tq4-g64 on localhost port 8083 with logs in the user's Library/Logs directory.

## Facts
- File: /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist
- Label: com.turboquant.serve
- Program: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/turboquant-serve-vlm
- Model path: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- Host: 127.0.0.1, Port: 8083
- RunAtLoad: true, KeepAlive: true
- Stdout: /Users/davec/Library/Logs/turboquant-serve.log, Stderr: /Users/davec/Library/Logs/turboquant-serve.err
- WorkingDirectory: /Users/davec/MCP_Local/turboquant-mlx
- File size: 1012 bytes, 28 lines, not truncated

## Concepts
- macOS LaunchAgent
- plist configuration
- VLM server
- MLX model serving

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`

_Importance: 4 · Confidence: 1_
