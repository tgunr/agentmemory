---
type: CommandRun
title: Read BetterTouchTool status item position preferences
description: queried macOS defaults for NSStatusItem position in com.hegenberg.bettertouchtool-setapp
resource: agentmemory://observation/obs_mtmzafok_c4b610584c0c
tags: ["macOS defaults", "BetterTouchTool", "NSStatusItem", "commandrun"]
timestamp: 2026-09-04T13:17:07.167484+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

Inspected macOS user defaults for BetterTouchTool (Setapp edition) to determine menu bar item positioning. Three status items were found with preferred position values, including one always-hidden item and two with position value 1 identified by UUIDs. This helps track where BTT menu bar extras are configured to appear.

## Facts
- Command: defaults read com.hegenberg.bettertouchtool-setapp 2>/dev/null | grep -B1 -A1 "NSStatusItem Preferred Position" | head -30
- NSStatusItem Preferred Position AlwaysHiddenFromHere = 50000
- NSStatusItem Preferred Position F79EF3C3-39DC-46A1-96A0-3E9161DAD278 = 1
- NSStatusItemInternal Preferred Position 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5 = 1
- Exit code: 0, no errors

## Concepts
- macOS defaults
- BetterTouchTool
- NSStatusItem

## Files
- `com.hegenberg.bettertouchtool-setapp`

_Importance: 3 · Confidence: 1_
