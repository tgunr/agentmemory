---
type: CommandRun
title: Verified OpenWarp macOS processes are running
description: Process check for warp-oss and its terminal-server child
resource: agentmemory://observation/obs_mucgsx7b_7c441653ddf6
tags: ["macOS process inspection", "warp-oss", "terminal-server", "ps aux", "commandrun"]
timestamp: 2026-09-22T09:21:37.554471+00:00
source: agentmemory
session_id: 20260922_040220_927462
importance: 1
confidence: 1
---
# Summary

The terminal check confirmed the OpenWarp macOS application and its terminal-server child process are active. This suggests the expected service/process stack is running, which is useful for diagnosing whether a terminal session is backed by the correct warp-oss process.

## Facts
- Command slept 3 seconds, then listed processes matching /Applications/OpenWarp.app/Contents/MacOS/warp-oss with rg, excluding rg itself.
- PID 28363 is running /Applications/OpenWarp.app/Contents/MacOS/warp-oss as user davec, state S, elapsed 0:02.24 at time of check.
- PID 28369 is running /Applications/OpenWarp.app/Contents/MacOS/warp-oss terminal-server --parent-pid=28363 as user davec, state S.
- Command exited with code 0 and no error output.

## Concepts
- macOS process inspection
- warp-oss
- terminal-server
- ps aux

## Files
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`

_Importance: 1 · Confidence: 1_
