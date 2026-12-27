---
type: CommandRun
title: Query BetterTouchTool menu bar item geometry via AppleScript
description: osascript retrieves position and size of "Kilo Usage" menu bar item
resource: agentmemory://observation/obs_mtm247i3_e7654c4b3c8f
tags: ["AppleScript", "macOS menu bar automation", "BetterTouchTool", "osascript", "UI element geometry", "commandrun"]
timestamp: 2026-09-03T21:48:29.304464+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal command used osascript to send an AppleScript to System Events, targeting the BetterTouchTool process. It successfully retrieved the screen position and dimensions of the "Kilo Usage" menu bar item on menu bar 2, returning x=3892, y=3, width=87, height=24. This geometry data likely supports UI automation or overlay positioning logic.

## Facts
- Executed osascript AppleScript targeting System Events process "BetterTouchTool"
- Queried menu bar item "Kilo Usage" of menu bar 2 for position and size
- Returned output: 3892, 3, 87, 24 (x=3892, y=3, width=87, height=24)
- Exit code 0, no error output

## Concepts
- AppleScript
- macOS menu bar automation
- BetterTouchTool
- osascript
- UI element geometry

_Importance: 4 · Confidence: 1_
