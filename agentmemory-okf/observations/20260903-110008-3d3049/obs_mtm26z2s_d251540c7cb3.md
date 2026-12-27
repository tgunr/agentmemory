---
type: CommandRun
title: Retrieved BetterTouchTool menu bar item position and size
description: macOS terminal command via post_tool_call hook
resource: agentmemory://observation/obs_mtm26z2s_d251540c7cb3
tags: ["AppleScript", "BetterTouchTool", "macOS menu bar automation", "osascript", "commandrun"]
timestamp: 2026-09-03T21:50:38.352588+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal command copied a BetterTouchTool screenshot to /tmp/mb4.png and used AppleScript to retrieve the screen position and size of the "Kilo Usage" menu bar item, returning 3892, 3, 87, 24. This provides precise UI element geometry for overlay or interaction purposes.

## Facts
- Copied screenshot from /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788472230359.png to /tmp/mb4.png
- AppleScript queried BetterTouchTool menu bar 2 item "Kilo Usage" via osascript
- Returned coordinates: x=3892, y=3, width=87, height=24
- Command exited with code 0 and no error

## Concepts
- AppleScript
- BetterTouchTool
- macOS menu bar automation
- osascript

## Files
- `/tmp/mb4.png`
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788472230359.png`

_Importance: 3 · Confidence: 1_
