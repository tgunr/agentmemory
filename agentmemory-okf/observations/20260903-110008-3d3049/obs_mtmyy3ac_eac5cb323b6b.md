---
type: CommandRun
title: Read BetterTouchTool status bar hidden items config
description: macOS defaults query for AlwaysHiddenFromHere position
resource: agentmemory://observation/obs_mtmyy3ac_eac5cb323b6b
tags: ["macOS defaults", "BetterTouchTool", "menu bar status items", "AlwaysHiddenFromHere", "commandrun"]
timestamp: 2026-09-04T13:07:31.233685+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal command queried macOS user defaults for BetterTouchTool (Setapp edition) to inspect menu bar status item positioning. The output confirms items marked AlwaysHiddenFromHere are assigned position value 50000, indicating they are hidden from the menu bar. This is relevant for understanding or modifying BTT's status bar visibility behavior.

## Facts
- Command read macOS defaults domain com.hegenberg.bettertouchtool-setapp
- Output shows "NSStatusItem Preferred Position AlwaysHiddenFromHere" = 50000
- Output shows "NSStatusItemInternal Preferred Position AlwaysHiddenFromHere" = 50000
- Exit code 0, no error

## Concepts
- macOS defaults
- BetterTouchTool
- menu bar status items
- AlwaysHiddenFromHere

_Importance: 3 · Confidence: 1_
