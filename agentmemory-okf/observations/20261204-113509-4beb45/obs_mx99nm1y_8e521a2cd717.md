---
type: FileRead
title: Read dxf-colorize script
description: Examining the purpose and usage of the dxf-colorize utility
resource: agentmemory://observation/obs_mx99nm1y_8e521a2cd717
tags: ["DXF colorization", "geometry flattening", "Python CLI tool", "spatial colormaps", "fileread"]
timestamp: 2026-12-04T17:37:20.998154+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 3
confidence: 1
---
# Summary

The user read the contents of the dxf-colorize script to understand its functionality. The tool is used for colorizing DXF entities for UV printing or CAD work using various color modes and spatial algorithms.

## Facts
- dxf-colorize is a Python-based tool for assigning per-shape colors to DXF drawings.
- It is non-destructive and generates new files with <base>_colorized.* suffixes.
- Supported modes include unique, palette, size, viridis, ramp, random, solid, and outline.
- It handles geometry flattening (splines/polylines to 2D polygons) and area/centroid computation.
- Output formats include DXF (true color), PNG/PDF (filled shapes), and PNG (outlines).

## Concepts
- DXF colorization
- geometry flattening
- Python CLI tool
- spatial colormaps

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 3 · Confidence: 1_
