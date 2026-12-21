---
type: CommandRun
title: dxf-colorize palette mode and default palette implementation
description: Inspected the dxf-colorize script to confirm palette assignment and --palette handling.
resource: agentmemory://observation/obs_mujvetx1_2ddfb0692a81
tags: ["DXF colorization", "CLI palette mode", "matplotlib.colors.to_rgb", "bbox collision avoidance", "Python script palette loading", "commandrun"]
timestamp: 2026-09-27T13:44:57.583887+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 4
confidence: 1
---
# Summary

Inspected dxf-colorize to understand how palette mode colors DXF entities and how custom palettes are loaded. The script provides a built-in 16-color palette and a flexible loader for comma-separated hex colors or a palette file, converting values to RGB through matplotlib. This is relevant for reproducible DXF coloring and avoiding color collisions between touching shapes.

## Facts
- dxf-colorize supports --mode unique, palette, size, gradient, and random; palette mode cycles a fixed vibrant palette and avoids giving touching shapes the same color using a bbox test.
- --palette SPEC applies only in palette mode and accepts comma-separated hex colors or a file path; the default is a built-in 16-color vibrant palette.
- DEFAULT_PALETTE contains exactly 16 hex colors: #FF1E56, #FF9A00, #FFE600, #C6FF00, #7CFC00, #00E676, #00E5C3, #00C2FF, #2979FF, #651FFF, #AA00FF, #F500F5, #FF4081, #FF6E40, #00B8D4, #FFAB00.
- load_palette(spec) imports matplotlib.colors as mc; if spec is None it converts DEFAULT_PALETTE with matplotlib.colors.to_rgb; if os.path.isfile(spec) it reads the file, otherwise it treats spec as text; it replaces newlines with commas, splits on commas, strips tokens, converts each hex with matplotlib.colors.to_rgb, and falls back to DEFAULT_PALETTE if the result is empty.
- assign(mode, items, palette_spec=None) handles items as a list of dicts with keys pts, area, closed, and is_frame.

## Concepts
- DXF colorization
- CLI palette mode
- matplotlib.colors.to_rgb
- bbox collision avoidance
- Python script palette loading

## Files
- `~/usr/bin/dxf-colorize`

_Importance: 4 · Confidence: 1_
