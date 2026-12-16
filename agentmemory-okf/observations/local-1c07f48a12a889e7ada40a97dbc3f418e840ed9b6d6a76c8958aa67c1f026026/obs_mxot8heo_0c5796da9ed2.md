---
type: file_write
title: Create window list inspection script
description: Writing a Swift script to query macOS window information
resource: agentmemory://observation/obs_mxot8heo_0c5796da9ed2
tags: ["CoreGraphics", "macOS Window Management", "Swift", "CGWindowListCopyWindowInfo", "file_write"]
timestamp: 2026-12-15T14:42:00.096249+00:00
source: agentmemory
session_id: local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026
importance: 4
confidence: 1
---
# Summary

A Swift script was written to programmatically inspect macOS windows. It specifically targets windows owned by processes containing "warp" to retrieve their bounds and layer information, likely for debugging window management or layout issues.

## Facts
- Script uses CoreGraphics to list windows
- Filters windows where the owner name contains "warp"
- Outputs window owner, title, bounds, and layer
- File path: /Users/davec/.hermes/kanban/workspaces/t_86c71b3d/winlist.swift

## Concepts
- CoreGraphics
- macOS Window Management
- Swift
- CGWindowListCopyWindowInfo

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_86c71b3d/winlist.swift`

_Importance: 4 · Confidence: 1_
