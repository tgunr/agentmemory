---
type: file_edit
title: DXFSceneRenderer: detect frame shape and render it as border/background
description: /Users/davec/Desktop/DXF/QuickLook/Shared/DXFSceneRenderer.swift
resource: agentmemory://observation/obs_mw6yro0w_57deacd41176
tags: ["DXF rendering", "frame detection", "render passes", "CoreGraphics path stroking", "file_edit"]
timestamp: 2026-11-07T22:17:19.706984+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 6
confidence: 1
---
# Summary

A closed outline covering nearly the entire drawing is the art's frame/border rather than a shape, so filling it would paint over everything else. The renderer now detects such a frame, fills its interior with the background color first, excludes it from normal shape fills, and strokes it distinctly as a border in the final pass.

## Facts
- Added frame detection: a closed shape with more than 2 points covering at least 95% of bounds (coverage(of:within:) >= 0.95) is treated as the art's frame/border, not a fillable shape
- Pass 1 now fills the frame interior with style.background before any shape fills
- Pass 2 fills (when style.fillAlpha > 0) now skips the frameIndex shape
- Pass 3 (separations/open geometry) iterates with index and strokes the frame with style.openStroke at lineWidth * 2; other closed shapes keep outline stroke as before
- Previously there were only two passes: fills then separations; now three passes

## Concepts
- DXF rendering
- frame detection
- render passes
- CoreGraphics path stroking

## Files
- `/Users/davec/Desktop/DXF/QuickLook/Shared/DXFSceneRenderer.swift`

_Importance: 6 · Confidence: 1_
