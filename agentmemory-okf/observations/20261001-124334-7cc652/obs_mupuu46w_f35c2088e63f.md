---
type: FileRead
title: Read dxf-colorize Python script (partial)
description: /Users/davec/usr/bin/dxf-colorize, lines 1-40 of 589
resource: agentmemory://observation/obs_mupuu46w_f35c2088e63f
tags: ["DXF colorization", "UV printing", "CAD color work", "spline/polyline flattening", "HATCH fills", "golden-angle hues", "fileread"]
timestamp: 2026-10-01T18:15:28.180039+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the first 40 lines of a 589-line Python CLI tool that colorizes DXF entities for UV printing and plotting. The script flattens splines/polylines to 2-D polygons, computes area/centroid, detects a frame shape, assigns colors by mode, and writes colorized DXF plus PNG/PDF render outputs. The read was truncated, so the full implementation remains unseen.

## Facts
- File path: /Users/davec/usr/bin/dxf-colorize
- Total lines: 589, file size: 27091 bytes, read truncated at line 40
- Purpose: Assign per-shape colors to DXF drawings (SPLINE, LWPOLYLINE, POLYLINE) for UV printing/plotting/CAD color work
- Non-destructive: source file never modified; outputs are new <base>_colorized.* variant files
- Supported --mode values: unique, palette, size, viridis, ramp, random, solid, outline; default is unique
- Outputs: <base>_colorized.dxf, <base>_print.png/pdf, <base>_preview.png
- Palette mode avoids giving touching shapes the same color using a bbox test
- Default behavior uses golden-angle hues for unique vibrant colors per shape

## Concepts
- DXF colorization
- UV printing
- CAD color work
- spline/polyline flattening
- HATCH fills
- golden-angle hues

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 4 · Confidence: 1_
