---
type: FileRead
title: Read dxf-colorize DXF coloring utility script
description: Inspected Python utility for non-destructive per-shape DXF colorization
resource: agentmemory://observation/obs_mumlxmju_73d716344b1e
tags: ["DXF", "ezdxf", "polyline flattening", "solid HATCH", "color palette assignment", "golden-angle coloring", "matplotlib colormaps", "non-destructive file processing", "fileread"]
timestamp: 2026-09-29T11:42:56.871226+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 3
confidence: 1
---
# Summary

The tool observation shows the docstring and initial implementation of dxf-colorize, a Python DXF coloring utility. It defines non-destructive output generation, frame detection, five color modes, optional HATCH fills, and print/preview verification. This is relevant for using or extending the script and understanding its defaults and dependencies.

## Facts
- The script is a Python 3 utility that assigns per-shape colors to DXF drawings for UV printing, plotting, or CAD color work.
- It is non-destructive: the source DXF is never modified and all outputs are new base-named variant files.
- It reads the DXF, flattens SPLINE and LWPOLYLINE/POLYLINE geometry into 2-D polygons, and computes each shape area and centroid.
- A closed shape covering about 95 percent of drawing extents is treated as the frame or background: excluded from fills but still colored in the DXF.
- Modes are unique (default, vibrant golden-angle hues per shape), palette (fixed palette with bbox test to avoid touching shapes sharing color), size (plasma by shape size), gradient (viridis by x+y position), and random (shuffled pastel palette).
- Outputs include a colorized DXF with original geometry plus per-entity true color, an optional solid HATCH version with --hatch, print PNG/PDF with shapes filled on white and big shapes drawn first, and a preview outline PNG.
- It verifies the print PNG by counting distinct fill colors.
- Options include --palette as comma-separated hex colors or a text file with one hex color per line, default built-in 16-color vibrant palette; --outdir defaults next to the source; --help; and any input extension is accepted based on content, not filename.
- Dependencies are python3 with ezdxf, matplotlib, numpy, and pillow, tested in a pyenv 3.13.2 environment.
- Imports include argparse, colorsys, math, os, sys, Counter, and numpy, with ezdxf imported lazily.

## Concepts
- DXF
- ezdxf
- polyline flattening
- solid HATCH
- color palette assignment
- golden-angle coloring
- matplotlib colormaps
- non-destructive file processing

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 3 · Confidence: 1_
