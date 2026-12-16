---
type: CommandRun
title: Inspect WarpOss windows and processes
description: Using Swift and ps to debug window visibility and running instances
resource: agentmemory://observation/obs_mxosls7t_e0cb80eb9d5f
tags: ["macOS Window Management", "CoreGraphics", "Process Inspection", "Swift scripting", "commandrun"]
timestamp: 2026-12-15T14:24:21.017492+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 4
confidence: 1
---
# Summary

The agent ran a Swift script to enumerate macOS windows filtered by the owner name "warp" and checked running processes. This was done to determine which WarpOss windows are currently onscreen and to identify active process instances.

## Facts
- A Swift script was executed to query CGWindowListCopyWindowInfo for windows owned by "warp".
- Found several WarpOss window entries with IDs 1203, 1204, 1205, 1206, 1207, and 1208.
- Window ID 1203 is the only one marked as onscreen (onscreen=1).
- Two active processes for 'warp-oss' were identified via ps with PIDs 12366 and 12412.

## Concepts
- macOS Window Management
- CoreGraphics
- Process Inspection
- Swift scripting

## Files
- `~/.hermes/cache/scratch/winshot.swift`

_Importance: 4 · Confidence: 1_
