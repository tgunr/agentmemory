---
type: file_edit
title: Replace bbox overlap with exact polygon intersection in palette mode
description: dxf-colorize palette coloring now uses bbox prefilter plus matplotlib Path intersection
resource: agentmemory://observation/obs_muiwtug2_e0b450c0c657
tags: ["polygon intersection", "bounding box prefilter", "matplotlib Path", "palette color assignment", "greedy graph coloring", "DXF colorization", "file_edit"]
timestamp: 2026-09-26T21:36:51.549990+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 6
confidence: 1
---
# Summary

The palette-color assignment in /Users/davec/usr/bin/dxf-colorize previously treated any bbox overlap as a touch, causing overly conservative color exclusions. It now uses the inflated bboxes as a fast prefilter and then tests true polygon overlap with matplotlib Path.intersects_path, so only genuinely intersecting shapes block a palette color.

## Facts
- In mode == 'palette', items are sorted by descending area (big first) and assigned palette colors avoiding neighbors that touch.
- Bbox inflation remains 1% of the drawing extent (pad = 0.01 * max(width, height)) but is now only a prefilter.
- Added lazy construction of a paths dict mapping item index to matplotlib.path.Path, built on first need.
- Exact overlap test uses MplPath.intersects_path(other, filled=True) in both directions between the new polygon and nearby assigned polygons.
- Fallback color pick is k % P when all palette colors are in the touching set.
- File modified externally since last read; re-read before next write.

## Concepts
- polygon intersection
- bounding box prefilter
- matplotlib Path
- palette color assignment
- greedy graph coloring
- DXF colorization

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 6 · Confidence: 1_
