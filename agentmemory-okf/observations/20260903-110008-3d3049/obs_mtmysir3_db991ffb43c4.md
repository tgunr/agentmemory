---
type: CommandRun
title: Query BetterTouchTool menu bar items via AppleScript
description: osascript command run in terminal
resource: agentmemory://observation/obs_mtmysir3_db991ffb43c4
tags: ["AppleScript", "System Events", "BetterTouchTool", "status menu items", "commandrun"]
timestamp: 2026-09-04T13:03:11.337310+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

Ran an osascript command via terminal to inspect BetterTouchTool's menu bar items through System Events. The query returned two status menu items with empty titles and descriptions, and the command exited successfully with code 0. This appears to be reconnaissance of the system status bar/menubar state.

## Facts
- Used osascript to send AppleScript to System Events targeting process "BetterTouchTool"
- Script iterated over menu bar items of menu bar 2, collecting title and description of each
- Output returned two items: "title= desc=status menu" and "title= desc=status menu"
- Exit code was 0 with no error output

## Concepts
- AppleScript
- System Events
- BetterTouchTool
- status menu items

_Importance: 3 · Confidence: 1_
