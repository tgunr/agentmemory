---
type: discovery
title: Inspect turboquant LaunchAgent configuration
description: Checking system persistence and service parameters for turboquant-mlx
resource: agentmemory://observation/obs_mt9vrt6z_eb2e9a8a449a
tags: ["macOS LaunchAgents", "launchd", "plist configuration", "background services", "discovery"]
timestamp: 2026-08-26T09:17:39.080447+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

The user inspected the macOS LaunchAgent for the turboquant service to verify its configuration. The discovery confirms that the turboquant-serve-vlm process is managed by launchd, running a specific Qwen model on port 8000.

## Facts
- LaunchAgent file located at /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist
- Service runs /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/turboquant-serve-vlm
- Model path: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- Service hosts on 127.0.0.1:8000
- KeepAlive and RunAtLoad are both set to true
- Logs are directed to /Users/davec/Library/Logs/turboquant-serve.log and .err

## Concepts
- macOS LaunchAgents
- launchd
- plist configuration
- background services

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/turboquant-serve-vlm`

_Importance: 5 · Confidence: 1_
