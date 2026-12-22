---
type: FileRead
title: Read dxf-colorize colorization modes and CLI setup
description: /Users/davec/usr/bin/dxf-colorize lines 270-326
resource: agentmemory://observation/obs_mun3i05x_2c41fcc2ea94
tags: ["DXF colorization modes", "matplotlib colormaps", "argparse CLI", "fileread"]
timestamp: 2026-09-29T19:54:41.105647+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

Read the middle section of dxf-colorize showing implementations of six colorization modes (size, gradient, ramp, solid, outline, random) and the start of main() argument parsing. This reveals how DXF entities are assigned RGB colors based on different heuristics and user options.

## Facts
- File read: /Users/davec/usr/bin/dxf-colorize, offset 270, limit 90
- Mode 'size' colors by log-normalized area using matplotlib plasma colormap
- Mode 'gradient' colors by diagonal centroid sweep using viridis colormap
- Mode 'ramp' uses LinearSegmentedColormap with adjustable rate (default 50, range 0-100)
- Mode 'solid' applies a single hex color (default #FF3355) to all items
- Mode 'outline' returns CYAN_OUTLINE for all items
- Mode 'random' uses a shuffled pastel palette with random seed 7
- main() begins at line 328 with argparse; mode choices include unique, palette, size, gradient, ramp, random, solid, outline
- Unknown modes trigger die() with error message

## Concepts
- DXF colorization modes
- matplotlib colormaps
- argparse CLI

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 4 · Confidence: 1_
