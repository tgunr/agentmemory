---
type: CommandRun
title: Inspected warp processes and windows via terminal
description: Diagnostic check of OpenWarp.app processes, frontmost app, and window titles
resource: agentmemory://observation/obs_mucvg8q5_d12b01f2b00e
tags: ["macOS process inspection", "AppleScript System Events", "warp terminal", "OpenWarp.app", "commandrun"]
timestamp: 2026-09-22T16:11:40.198469+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Ran a terminal diagnostic to enumerate warp processes, identify the frontmost app, and list all visible windows of warp-ish processes using ps, grep, awk, and AppleScript/System Events. The output confirms OpenWarp is running with a main process and terminal-server subprocess, but its visible windows are only "Settings" dialogs, not active terminal editor windows. This matters for understanding whether warp is actively being used or just running in the background.

## Facts
- Two warp processes running: PID 86074 (warp-oss) and PID 86077 (warp-oss terminal-server)
- Both processes located at /Applications/OpenWarp.app/Contents/MacOS/warp-oss
- Frontmost application at time of check: Safari
- Warp windows detected: two instances of "warp-oss | Settings" with AXResizeable=false
- No warp terminal editor windows appeared in the window listing

## Concepts
- macOS process inspection
- AppleScript System Events
- warp terminal
- OpenWarp.app

## Files
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`

_Importance: 3 · Confidence: 1_
