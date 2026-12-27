---
type: CommandRun
title: Inspected BetterTouchTool menu bar presence and status item settings
description: macOS terminal diagnostics via osascript and defaults
resource: agentmemory://observation/obs_mtmyzphj_6124d04f2e1f
tags: ["macOS menu bar", "BetterTouchTool", "NSStatusItem visibility", "defaults read", "commandrun"]
timestamp: 2026-09-04T13:08:46.658681+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to check whether BetterTouchTool is running in the menu bar and to inspect its status item visibility preferences. The osascript query returned 2 menu bar items, and defaults read revealed AlwaysHiddenFromHere and per-UUID position settings, indicating BetterTouchTool status items are configured but hidden from the menu bar.

## Facts
- osascript reported BetterTouchTool has 2 menu bar items in menu bar 2
- defaults domain com.hegenberg.bettertouchtool-setapp contains NSStatusItem Preferred Position AlwaysHiddenFromHere = 50000
- NSStatusItemInternal Preferred Position 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5 = 1
- NSStatusItemInternal Preferred Position AlwaysHiddenFromHere = 50000

## Concepts
- macOS menu bar
- BetterTouchTool
- NSStatusItem visibility
- defaults read

## Files
- `com.hegenberg.bettertouchtool-setapp`

_Importance: 4 · Confidence: 1_
