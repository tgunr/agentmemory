---
type: file_edit
title: DXF frame threshold and fill order update
description: Renderer patch in Shared/DXFSceneRenderer.swift
resource: agentmemory://observation/obs_mw6yzrmn_e7b8b8f16132
tags: ["Swift rendering", "DXF", "QuickLook", "CGContext", "painter's algorithm", "file_edit"]
timestamp: 2026-11-07T22:23:37.627706+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 6
confidence: 1
---
# Summary

The patch lowers the frame detection threshold and replaces file-order fill painting with largest-first sorting. This changes DXF QuickLook rendering so nested shapes correctly paint over smaller ones instead of relying on source order.

## Facts
- Edited /Users/davec/Desktop/DXF/QuickLook/Shared/DXFSceneRenderer.swift.
- Frame detection threshold lowered from coverage 0.95 to 0.90 for a closed shape with more than two points.
- Fill pass still paints the frame interior with style.background before regular fills.
- Fill pass now filters closed shapes with more than two points and excludes frameIndex, then sorts by boundingArea descending; ties favor the later index.
- Updated comment states fills are painted biggest first so nested shapes paint on top, matching colorised exports.

## Concepts
- Swift rendering
- DXF
- QuickLook
- CGContext
- painter's algorithm

## Files
- `/Users/davec/Desktop/DXF/QuickLook/Shared/DXFSceneRenderer.swift`

_Importance: 6 · Confidence: 1_
