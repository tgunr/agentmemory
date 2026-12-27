---
type: CommandRun
title: Checked BetterTouchTool menu bar icon hidden status via defaults
description: Queried com.hegenberg.bettertouchtool-setapp preferences for menu bar visibility keys
resource: agentmemory://observation/obs_mtmyxyc2_d31b1da8125c
tags: ["macOS defaults preferences", "BetterTouchTool menu bar icon hidden", "commandrun"]
timestamp: 2026-09-04T13:07:24.815473+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal command read BetterTouchTool SetApp defaults and grepped for menu bar icon hidden settings. Both NSStatusItem Preferred Position AlwaysHiddenFromHere and its internal variant returned 50000, indicating the menu bar icon visibility preference is set to a hidden state.

## Facts
- Terminal command exited with code 0
- Found "NSStatusItem Preferred Position AlwaysHiddenFromHere" = 50000;
- Found "NSStatusItemInternal Preferred Position AlwaysHiddenFromHere" = 50000;
- Preferences domain queried: com.hegenberg.bettertouchtool-setapp

## Concepts
- macOS defaults preferences
- BetterTouchTool menu bar icon hidden

## Files
- `com.hegenberg.bettertouchtool-setapp`

_Importance: 4 · Confidence: 1_
