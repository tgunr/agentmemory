---
type: CommandRun
title: Queried BetterTouchTool menu bar item "Kilo Usage Meter"
description: Used osascript to read menu bar item title after 8s delay
resource: agentmemory://observation/obs_mtm1yn0i_1b08369fdfbb
tags: ["BetterTouchTool", "AppleScript osascript", "macOS menu bar automation", "commandrun"]
timestamp: 2026-09-03T21:44:09.467092+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

A terminal command slept 8 seconds then queried BetterTouchTool's menu bar item titled "Kilo Usage Meter" via AppleScript. The item was found and its title returned successfully, confirming it exists in menu bar 2.

## Facts
- Command slept 8 seconds then ran osascript against System Events process "BetterTouchTool"
- Queried title of menu bar item "Kilo Usage Meter" of menu bar 2
- Output returned "Kilo Usage Meter", exit code 0, no error

## Concepts
- BetterTouchTool
- AppleScript osascript
- macOS menu bar automation

_Importance: 2 · Confidence: 1_
