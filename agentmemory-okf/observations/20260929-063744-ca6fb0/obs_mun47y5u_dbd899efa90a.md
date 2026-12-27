---
type: FileRead
title: Read dxf-colorize Python script header
description: /Users/davec/usr/bin/dxf-colorize
resource: agentmemory://observation/obs_mun47y5u_dbd899efa90a
tags: ["DXF colorization", "per-entity true color", "non-destructive file output", "fileread"]
timestamp: 2026-09-29T20:14:51.567809+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 2
confidence: 1
---
# Summary

Read the header/usage section of the dxf-colorize script, which documents its DXF colorization workflow: flattening splines/polylines to 2-D polygons, computing area/centroid, detecting a frame background, assigning colors by mode, and writing DXF/PNG/PDF outputs. This establishes the tool's purpose and CLI options for future reference.

## Facts
- Tool read /Users/davec/usr/bin/dxf-colorize, a Python script for assigning per-shape colors to DXF drawings
- Script is non-destructive: source DXF is never modified; outputs are new *_colorized.* variant files
- Supported color modes: unique (default), palette, size, viridis, ramp, random, solid, outline
- Outputs include _colorized.dxf, _print.png/pdf (filled shapes), and _preview.png (outline render)
- Frame detection: closed shape covering ~95% of drawing extents is treated as background and excluded from fills
- Palette mode uses bbox test to avoid giving touching shapes the same color

## Concepts
- DXF colorization
- per-entity true color
- non-destructive file output

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 2 · Confidence: 1_
