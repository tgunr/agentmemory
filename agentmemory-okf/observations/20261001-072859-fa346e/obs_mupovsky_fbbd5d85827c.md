---
type: file_edit
title: Fix centered grid coverage in Multiboard geometry
description: Patched geometry.lua to generate a symmetric hole grid across both axes
resource: agentmemory://observation/obs_mupovsky_fbbd5d85827c
tags: ["Lua geometry", "PrusaSlicer plugin", "grid_holes", "radial clipping", "hole grid generation", "file_edit"]
timestamp: 2026-10-01T15:28:48.752467+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The patch corrects Multiboard hole-grid generation so the grid covers usable area on both sides of the origin instead of only one quadrant. This is important for centered plate layouts where holes would otherwise be missing on the negative coordinate sides.

## Facts
- Changed the grid_holes call from grid_holes(span, span, ...) to grid_holes(2 * span + 1, 2 * span + 1, ...) in /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/geometry.lua
- span is calculated as math.floor(clip_radius / pitch) + 1 when clip_radius is positive, otherwise 0; clip_radius is usable_outer - hole_dia / 2
- Updated comments explain that span counts intervals from the centre, so a centred grid needs 2*span+1 points per axis; the previous sizing would only cover the positive quadrant
- Patch succeeded; lint was skipped because no linter is configured for .lua files

## Concepts
- Lua geometry
- PrusaSlicer plugin
- grid_holes
- radial clipping
- hole grid generation

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/lib/geometry.lua`

_Importance: 5 · Confidence: 1_
