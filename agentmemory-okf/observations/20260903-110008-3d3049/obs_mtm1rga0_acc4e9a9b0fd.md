---
type: CommandRun
title: Query BetterTouchTool menu bar items via AppleScript
description: Enumerated menu bar 2 items of the BetterTouchTool process
resource: agentmemory://observation/obs_mtm1rga0_acc4e9a9b0fd
tags: ["AppleScript", "System Events", "menu bar enumeration", "BetterTouchTool", "commandrun"]
timestamp: 2026-09-03T21:38:34.148982+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

Ran an AppleScript via osascript to enumerate the titles of menu bar items in BetterTouchTool's menu bar 2. The result listed an unnamed item followed by "Kilo Usage Meter", confirming the app exposes a Kilo Usage Meter entry in that menu bar.

## Facts
- Command ran osascript against System Events to read menu bar items of BetterTouchTool process menu bar 2
- Output was ", Kilo Usage Meter"
- Exit code 0, no error
- Menu bar 2 contains an unnamed item followed by a "Kilo Usage Meter" item

## Concepts
- AppleScript
- System Events
- menu bar enumeration
- BetterTouchTool

_Importance: 2 · Confidence: 1_
