---
type: CommandRun
title: Restore and start turboquant.serve via launchd
description: Restoring a disabled plist and verifying the service is listening
resource: agentmemory://observation/obs_mupvsjfo_07518c8c3001
tags: ["launchd", "plist", "python module execution", "macOS service management", "turboquant_mlx", "commandrun"]
timestamp: 2026-10-01T18:42:14.235869+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 6
confidence: 1
---
# Summary

The user restored the turboquant service configuration by copying a backup plist to the active location and loading it via launchctl. The service successfully started, bound to port 8000, and is running the turboquant_mlx.serve module with specific model and metal-cache parameters.

## Facts
- Restored com.turboquant.serve.plist from a backup (.disabled-20260827)
- Service PID is 78377
- Service is listening on 127.0.0.1:8000
- Process: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python -m turboquant_mlx.serve
- Model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- RSS memory usage: 1907136 KB

## Concepts
- launchd
- plist
- python module execution
- macOS service management
- turboquant_mlx

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist.disabled-20260827`

_Importance: 6 · Confidence: 1_
