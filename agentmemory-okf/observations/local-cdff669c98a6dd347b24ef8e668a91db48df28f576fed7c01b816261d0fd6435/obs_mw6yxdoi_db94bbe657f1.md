---
type: file_edit
title: Fix QuickLook preview rendering size
description: Updated DXFPreviewProvider.swift to render using the context backing-store dimensions.
resource: agentmemory://observation/obs_mw6yxdoi_db94bbe657f1
tags: ["Swift", "QuickLook", "QLPreviewReply", "DXFSceneRenderer", "backing store scaling", "coordinate systems", "file_edit"]
timestamp: 2026-11-07T22:21:46.238531+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

The QuickLook preview provider was adjusted so the DXF renderer receives the actual backing-store dimensions from the preview context rather than a precomputed points-based size. This is intended to correct bitmap preview rendering when the host scale differs from the base size.

## Facts
- Patched /Users/davec/Desktop/DXF/QuickLook/PreviewExtension/DXFPreviewProvider.swift successfully.
- Changed the QLPreviewReply handler from DXFSceneRenderer.render(shapes: shapes, in: ctx, size: size) to compute canvas = CGSize(width: ctx.width, height: ctx.height) and pass size: canvas.
- Added a comment that the host provides a backing-store sized context in points multiplied by scale.
- Linter was skipped because no linter is configured for .swift files.

## Concepts
- Swift
- QuickLook
- QLPreviewReply
- DXFSceneRenderer
- backing store scaling
- coordinate systems

## Files
- `/Users/davec/Desktop/DXF/QuickLook/PreviewExtension/DXFPreviewProvider.swift`

_Importance: 4 · Confidence: 1_
