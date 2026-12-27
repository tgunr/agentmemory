---
type: CommandRun
title: Query BetterTouchTool menu bar items via AppleScript
description: macOS terminal command using osascript and System Events
resource: agentmemory://observation/obs_mtmyzwqt_c079c1450bc9
tags: ["AppleScript", "macOS System Events UI scripting", "menu bar automation", "BetterTouchTool", "commandrun"]
timestamp: 2026-09-04T13:08:56.064688+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal command executed an osascript AppleScript that interrogated System Events for BetterTouchTool's menu bar items. The script retrieved the position and size of each menu bar item on menu bar 2, finding two items at positions 44633 (size 3824) and 40493 (size 224). The command succeeded with exit code 0, providing data likely used for UI automation or menu bar inspection.

## Facts
- Command used osascript to send AppleScript to System Events targeting process "BetterTouchTool"
- Script queried menu bar 2, iterating through menu bar items to capture position and size of each
- Output returned two menu bar items: pos=44633 size=3824 and pos=40493 size=224
- Exit code was 0 with no error output

## Concepts
- AppleScript
- macOS System Events UI scripting
- menu bar automation
- BetterTouchTool

_Importance: 3 · Confidence: 1_
