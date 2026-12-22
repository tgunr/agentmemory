---
type: FileRead
title: dxf-colorize Python script read
description: /Users/davec/usr/bin/dxf-colorize
resource: agentmemory://observation/obs_mujm1il5_07ad1973f2b6
tags: ["DXF colorization", "ezdxf", "UV printing workflow", "fileread"]
timestamp: 2026-09-27T09:22:39.829684+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 3
confidence: 1
---
# Summary

Read the dxf-colorize utility script at /Users/davec/usr/bin/dxf-colorize. It is a Python CLI tool that flattens DXF entities to 2D polygons, computes area and centroid, assigns colors by mode, and writes colorized DXF plus PNG/PDF preview outputs non-destructively next to the source file.

## Facts
- Script assigns per-shape colors to DXF drawings (SPLINE, LWPOLYLINE, POLYLINE) for UV printing/plotting/CAD color work
- Non-destructive: source file never modified; outputs new *_colorized.dxf, _print.png/pdf, and _preview.png variants
- Color modes: unique (default, golden-angle hues), palette (fixed vibrant cycle, no touching shapes share color), size (plasma by area), gradient (viridis by x+y), random (shuffled pastel)
- Detects a background "frame" shape covering ~95% of drawing extents and excludes it from fills while still coloring it in the DXF
- Options include --mode, --palette (hex list or file), --outdir, --hatch (adds solid HATCH fills to DXF), and --help
- Dependencies: python3 with ezdxf, matplotlib, numpy, pillow; tested with pyenv 3.13.2 environment

## Concepts
- DXF colorization
- ezdxf
- UV printing workflow

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 3 · Confidence: 1_
