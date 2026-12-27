---
type: CommandRun
title: Queried BetterTouchTool menu bar via AppleScript
description: osascript using System Events to read menu bar items of process BetterTouchTool
resource: agentmemory://observation/obs_mtmz25wy_f64f1dee6515
tags: ["AppleScript", "macOS System Events", "BetterTouchTool", "osascript", "menu bar accessibility", "commandrun"]
timestamp: 2026-09-04T13:10:41.262589+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

A terminal command used osascript to query BetterTouchTool's menu bar entries through macOS System Events AppleScript. The script retrieved two status menu items, but both had empty titles, and one reported "missing value" for help text, suggesting limited accessibility metadata exposure for this status menu.

## Facts
- Command used osascript with AppleScript targeting process "BetterTouchTool" menu bar 2
- Script iterated menu bar items and printed title, description, and help for each
- Output returned two items, both with empty title and desc=[status menu]
- First item help=[BetterTouchTool], second item help=[missing value]
- Exit code was 0 with no error

## Concepts
- AppleScript
- macOS System Events
- BetterTouchTool
- osascript
- menu bar accessibility

_Importance: 2 · Confidence: 1_
