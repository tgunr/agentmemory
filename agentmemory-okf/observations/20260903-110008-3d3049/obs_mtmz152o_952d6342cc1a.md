---
type: CommandRun
title: Query BetterTouchTool menu bar item positions via AppleScript
description: osascript using System Events to read menu bar geometry
resource: agentmemory://observation/obs_mtmz152o_952d6342cc1a
tags: ["AppleScript", "macOS menu bar geometry", "BetterTouchTool", "System Events UI scripting", "commandrun"]
timestamp: 2026-09-04T13:09:53.518381+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

Ran an AppleScript through osascript to inspect BetterTouchTool menu bar item positions and sizes via System Events. Retrieved geometry for two menu bar items at the right side of the screen, likely to support window management or UI automation positioning decisions.

## Facts
- Command used osascript to tell System Events to query BetterTouchTool's menu bar 2 items
- Output: x=4496 y=3 w=38 h=24 and x=4082 y=3 w=2 h=24
- Exit code was 0 with no error output

## Concepts
- AppleScript
- macOS menu bar geometry
- BetterTouchTool
- System Events UI scripting

## Files
- `terminal`

_Importance: 4 · Confidence: 1_
