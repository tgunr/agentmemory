---
type: FileRead
title: Read turboquant serve LaunchAgent plist
description: /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist
resource: agentmemory://observation/obs_mta48nl0_e60d8a0bef59
tags: ["LaunchAgent", "launchd plist", "macOS daemon configuration", "fileread"]
timestamp: 2026-08-26T13:14:41.620683+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 3
confidence: 1
---
# Summary

Read the LaunchAgent property list that configures turboquant-serve to start automatically at login and stay alive. The script runs from the turboquant-mlx-work directory with logs written to the user's Library/Logs folder.

## Facts
- Label: com.turboquant.serve
- Program runs /bin/bash /Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh
- RunAtLoad and KeepAlive are both true
- WorkingDirectory: /Users/davec/MCP_Local/turboquant-mlx
- Logs go to /Users/davec/Library/Logs/turboquant-serve.log and .err
- File is 23 lines, 796 bytes, valid XML plist

## Concepts
- LaunchAgent
- launchd plist
- macOS daemon configuration

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`

_Importance: 3 · Confidence: 1_
