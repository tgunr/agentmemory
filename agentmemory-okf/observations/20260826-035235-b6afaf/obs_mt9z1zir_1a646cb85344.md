---
type: file_write
title: Create LaunchAgent plist for turboquant-serve
description: write_file to /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist
resource: agentmemory://observation/obs_mt9z1zir_1a646cb85344
tags: ["macOS LaunchAgent", "plist", "auto-start service", "KeepAlive", "file_write"]
timestamp: 2026-08-26T10:49:32.689105+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A LaunchAgent property list was written to automatically start and keep alive the turboquant-serve shell script from the MLX working directory, with logs directed to the user's Library/Logs folder. This sets up a persistent macOS background service for the TurboQuant MLX inference server.

## Facts
- Wrote 796-byte macOS LaunchAgent plist at /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist
- Label: com.turboquant.serve; ProgramArguments run /bin/bash /Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh
- RunAtLoad and KeepAlive both true; WorkingDirectory /Users/davec/MCP_Local/turboquant-mlx
- Stdout/stderr routed to /Users/davec/Library/Logs/turboquant-serve.log/.err
- Output verified: bytes_written 796, dirs_created true, verified true

## Concepts
- macOS LaunchAgent
- plist
- auto-start service
- KeepAlive

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`

_Importance: 5 · Confidence: 1_
