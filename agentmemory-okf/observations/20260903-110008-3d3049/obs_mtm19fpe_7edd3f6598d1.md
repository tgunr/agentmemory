---
type: CommandRun
title: Queried BetterTouchTool menu bar items via AppleScript
description: osascript inspected System Events process "BetterTouchTool" menu bar 2
resource: agentmemory://observation/obs_mtm19fpe_7edd3f6598d1
tags: ["AppleScript", "osascript", "BetterTouchTool", "macOS menu bar / status menu items", "Kilo Usage Meter", "commandrun"]
timestamp: 2026-09-03T21:24:33.594132+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

Ran an osascript AppleScript to enumerate BetterTouchTool's menu bar 2 items through System Events. The query succeeded and revealed two status menu entries, one labeled "Kilo Usage Meter", indicating that app's menu bar icon is present and accessible via BetterTouchTool. This is likely a check for the presence of the Kilo Usage Meter status item on macOS.

## Facts
- Command used osascript to tell application "System Events" to list menu bar items of menu bar 2 for process "BetterTouchTool"
- Output returned two items: "status menu | missing value" and "status menu | Kilo Usage Meter"
- Exit code was 0 with no error

## Concepts
- AppleScript
- osascript
- BetterTouchTool
- macOS menu bar / status menu items
- Kilo Usage Meter

## Files
- `/usr/bin/osascript`

_Importance: 3 · Confidence: 1_
