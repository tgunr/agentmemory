---
type: CommandRun
title: macOS screen resolution detected via terminal
description: Ran osascript, system_profiler, and Swift/AppKit to query display dimensions
resource: agentmemory://observation/obs_mucvsyc3_9a54d9304daa
tags: ["macOS screen resolution", "NSScreen AppKit", "display scaling", "commandrun"]
timestamp: 2026-09-22T16:21:33.265371+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to determine the macOS display size using three methods: Finder desktop bounds, system_profiler SPDisplaysDataType, and Swift with AppKit NSScreen. All methods consistently report a 5120 x 1440 point screen at scale factor 1.0, with the visible frame being 1409 points tall (31 points reserved for the menu bar). This information is relevant for UI layout and window sizing decisions.

## Facts
- Logical screen bounds (points): 0, 0, 5120, 1440
- Scaled resolution: 5120 x 1440 @ 60.00Hz, UI looks like 5120 x 1440
- NSScreen.main frame: (0.0, 0.0, 5120.0, 1440.0)
- NSScreen.main visibleFrame: (0.0, 0.0, 5120.0, 1409.0)
- Backing scale factor: 1.0
- Command exit code: 0

## Concepts
- macOS screen resolution
- NSScreen AppKit
- display scaling

_Importance: 4 · Confidence: 1_
