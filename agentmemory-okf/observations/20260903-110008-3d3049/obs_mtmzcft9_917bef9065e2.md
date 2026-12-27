---
type: CommandRun
title: osascript AXDescription type coercion error for BetterTouchTool
description: Terminal command querying BetterTouchTool menu bar accessibility attributes via AppleScript
resource: agentmemory://observation/obs_mtmzcft9_917bef9065e2
tags: ["AppleScript", "osascript", "macOS accessibility API", "AXAttributes", "BetterTouchTool", "System Events menu bar automation", "commandrun"]
timestamp: 2026-09-04T13:18:40.649466+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal command used osascript to query BetterTouchTool's first menu bar item via macOS System Events accessibility API. The script successfully addressed the menu bar item but failed when coercing the AXDescription attribute to Unicode text, returning an AppleScript type coercion error as standard output with exit code 0.

## Facts
- osascript AppleScript targeted System Events process "BetterTouchTool", menu bar 2, item 1
- Script attempted to return AXTitle and AXDescription attributes joined by " | "
- AppleScript error: cannot convert AXDescription attribute value (class valL / class attr) to Unicode text
- Command exit code was 0; AppleScript error was returned as stdout output text

## Concepts
- AppleScript
- osascript
- macOS accessibility API
- AXAttributes
- BetterTouchTool
- System Events menu bar automation

_Importance: 4 · Confidence: 1_
