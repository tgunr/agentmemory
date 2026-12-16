---
type: CommandRun
title: Execute Swift script to locate SecurityAgent window
description: Using CoreGraphics to inspect window bounds and layers
resource: agentmemory://observation/obs_mxos56ym_026e06d2751b
tags: ["CoreGraphics", "macOS Window Management", "Swift scripting", "CGWindowListCopyWindowInfo", "commandrun"]
timestamp: 2026-12-15T14:11:26.974133+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

A temporary Swift script was written and executed to identify the screen coordinates and layer information of the SecurityAgent window. This helps determine the visual state and position of security-related UI elements.

## Facts
- Script uses CGWindowListCopyWindowInfo to iterate through all windows.
- Filters for windows owned by "SecurityAgent" or containing "warp".
- Found two SecurityAgent windows: one at [0, 940, 500, 500] on layer 0, and another at [2343, 338, 434, 186] on layer 1000 (onscreen).

## Concepts
- CoreGraphics
- macOS Window Management
- Swift scripting
- CGWindowListCopyWindowInfo

## Files
- `~/.hermes/cache/scratch/winpos.swift`

_Importance: 5 · Confidence: 1_
