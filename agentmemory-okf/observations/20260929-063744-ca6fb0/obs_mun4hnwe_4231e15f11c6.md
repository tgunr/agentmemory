---
type: file_edit
title: Fix symmetry color ramp to measure perpendicular distance from axis
description: dxf-colorize: mirrored shapes now get identical colors
resource: agentmemory://observation/obs_mun4hnwe_4231e15f11c6
tags: ["symmetry axis", "perpendicular distance", "color ramp normalization", "DXF colorize", "file_edit"]
timestamp: 2026-09-29T20:22:24.827659+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 6
confidence: 1
---
# Summary

The patch corrects the symmetry coloring logic. Previously the ramp was measured along the axis direction, so mirrored pairs had opposite signed distances and different colors. Now distance is measured perpendicular to the axis (via the normal vector), so symmetric shapes on either side map to the same normalized position and get identical colors.

## Facts
- File edited: /Users/davec/usr/bin/dxf-colorize (lines around 368-385)
- Old code computed signed distance along the axis: d = rel @ [ux, uy]
- New code computes signed distance FROM the axis using normal: nrm = [-uy, ux]; sdist = rel @ nrm
- Per-side half-ramp now derived from max perpendicular extent: hp = max(sdist[pos]), hn = -min(sdist[~pos])
- Goal: mirrored shapes across the symmetry axis receive identical color values

## Concepts
- symmetry axis
- perpendicular distance
- color ramp normalization
- DXF colorize

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 6 · Confidence: 1_
