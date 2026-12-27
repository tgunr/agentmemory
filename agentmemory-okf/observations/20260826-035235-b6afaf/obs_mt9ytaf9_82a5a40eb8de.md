---
type: FileRead
title: Read turboquant-serve LaunchAgent plist
description: macOS LaunchAgent configuration for turboquant VLM model server
resource: agentmemory://observation/obs_mt9ytaf9_82a5a40eb8de
tags: ["macOS LaunchAgent", "plist configuration", "VLM model server", "background service", "fileread"]
timestamp: 2026-08-26T10:42:46.912688+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Read a macOS LaunchAgent property list that configures turboquant-serve as a persistent background service. The service launches a VLM model server using the Qwen3.8-27B model on localhost port 8000, with auto-start at load and keepalive enabled, running from the turboquant-mlx virtual environment.

## Facts
- File path: /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist
- Label: com.turboquant.serve
- Executable: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/turboquant-serve-vlm
- Model: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- Host: 127.0.0.1, Port: 8000
- RunAtLoad: true, KeepAlive: true
- Working directory: /Users/davec/MCP_Local/turboquant-mlx
- Log paths: /Users/davec/Library/Logs/turboquant-serve.log and .err
- File size: 1012 bytes, 28 lines, not truncated

## Concepts
- macOS LaunchAgent
- plist configuration
- VLM model server
- background service

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`

_Importance: 4 · Confidence: 1_
