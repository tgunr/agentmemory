---
type: CommandRun
title: OpenWarp processes found running on macOS
description: ps aux output shows warp-oss main app and terminal-server subprocess
resource: agentmemory://observation/obs_mucv4cl9_b54259fab869
tags: ["process inspection", "macOS", "OpenWarp", "terminal-server subprocess", "commandrun"]
timestamp: 2026-09-22T16:02:25.336621+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

A process listing confirmed OpenWarp is running with two active processes: the main warp-oss application and a terminal-server subprocess spawned with parent PID 86074. This verifies the OpenWarp binary is executing and its terminal server component is operational.

## Facts
- PID 86074: /Applications/OpenWarp.app/Contents/MacOS/warp-oss (main app, started 10:13AM)
- PID 86077: warp-oss terminal-server --parent-pid=86074 (child terminal server)
- User: davec; both processes running on macOS
- Command exit code: 0, no errors

## Concepts
- process inspection
- macOS
- OpenWarp
- terminal-server subprocess

## Files
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`

_Importance: 2 · Confidence: 1_
