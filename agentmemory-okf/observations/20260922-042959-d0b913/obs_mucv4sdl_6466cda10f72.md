---
type: CommandRun
title: Queried macOS accessibility attributes for warp-oss windows
description: osascript via System Events for unix id 86074
resource: agentmemory://observation/obs_mucv4sdl_6466cda10f72
tags: ["macOS accessibility API", "osascript AppleScript", "AXWindow attributes", "warp-oss", "commandrun"]
timestamp: 2026-09-22T16:02:45.796379+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

An osascript AppleScript was executed to inspect accessibility attributes of windows belonging to process 86074 (warp-oss). The script retrieved name, position, size, and AX attributes for two windows, identifying Greeting as the main window. This appears to be reconnaissance of the Warp terminal application's window state on macOS.

## Facts
- Process name: warp-oss, unix id: 86074
- Two windows found: Greeting (AXMain=true) and Settings (AXMain=false)
- Both windows: AXRole=AXWindow, AXSubrole=AXStandardWindow, AXResizeable implied, not fullscreen, not minimized
- Greeting position=185483, size=19201049; Settings position=152531, size=19201049
- Script executed successfully, exit_code=0

## Concepts
- macOS accessibility API
- osascript AppleScript
- AXWindow attributes
- warp-oss

## Files
- `/dev/null`

_Importance: 3 · Confidence: 1_
