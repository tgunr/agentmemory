---
type: CommandRun
title: Inspect Warp process window info and process tree
description: Debugging PID 12366 window bounds and child processes
resource: agentmemory://observation/obs_mxosotsn_5aab5ba9161f
tags: ["macOS Window Management", "CoreGraphics", "process tree", "Swift window query", "commandrun"]
timestamp: 2026-12-15T14:26:43.031630+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 4
confidence: 1
---
# Summary

Executed a Swift script to query CoreGraphics window list for windows owned by 'warp'. Combined this with ps/awk to map the process hierarchy and window geometry for PID 12366.

## Facts
- Process 12366 (warp-oss) has multiple window IDs (1203, 1204, 1205, 1206, 1207, 1208).
- Window 1203 is the only one marked as onscreen (onscreen=1) with bounds [X: 1920, Y: 184, Width: 1991, Height: 1167].
- The process tree shows PID 12412 is a child of 12366 running 'terminal-server'.
- PID 12823 is a zsh shell running under the terminal-server.

## Concepts
- macOS Window Management
- CoreGraphics
- process tree
- Swift window query

## Files
- `~/.hermes/cache/scratch/winpid.swift`

_Importance: 4 · Confidence: 1_
