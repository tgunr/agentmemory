---
type: CommandRun
title: Discovered BetterTouchTool menu bar item: Kilo Usage Meter
description: osascript queried System Events for BetterTouchTool process menu bar attributes
resource: agentmemory://observation/obs_mtm1q57i_be2acc53ed2c
tags: ["AppleScript", "macOS accessibility API (AXTitle, AXDescription)", "BetterTouchTool menu bar", "osascript", "commandrun"]
timestamp: 2026-09-03T21:37:33.145131+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

An AppleScript via osascript interrogated the BetterTouchTool process through macOS System Events accessibility APIs, enumerating menu bar 2 items. The only discoverable title was "Kilo Usage Meter", indicating a menu bar presence for that utility within BetterTouchTool.

## Facts
- Command used osascript with AppleScript to tell System Events to inspect process "BetterTouchTool"
- Script iterated menu bar items of menu bar 2, logging AXTitle and AXDescription attributes
- Output revealed a single menu bar item titled "Kilo Usage Meter"
- Exit code was 0 with no errors

## Concepts
- AppleScript
- macOS accessibility API (AXTitle, AXDescription)
- BetterTouchTool menu bar
- osascript

_Importance: 3 · Confidence: 1_
