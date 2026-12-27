---
type: CommandRun
title: osascript queries BetterTouchTool menu bar items via System Events
description: AppleScript executed through osascript to enumerate menu bar 2 items
resource: agentmemory://observation/obs_mtmzh8tx_1c0fe9cc8024
tags: ["AppleScript", "System Events", "macOS menu bar inspection", "osascript", "commandrun"]
timestamp: 2026-09-04T13:22:24.880779+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

An osascript command ran an AppleScript that asked System Events to enumerate menu bar items belonging to the BetterTouchTool process. The script returned two menu bar entries with their screen positions and sizes, indicating BetterTouchTool has a presence in the macOS menu bar. This is a diagnostic inspection of menu bar integration.

## Facts
- Command used osascript with AppleScript targeting System Events process "BetterTouchTool"
- Script iterated menu bar items of menu bar 2, capturing position and size of each item
- Output returned two items: pos=44633 size=3824 and pos=40493 size=224
- Exit code was 0 with no error output

## Concepts
- AppleScript
- System Events
- macOS menu bar inspection
- osascript

_Importance: 3 · Confidence: 1_
