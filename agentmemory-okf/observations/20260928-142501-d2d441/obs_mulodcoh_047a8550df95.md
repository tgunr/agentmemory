---
type: CommandRun
title: dxf-colorize help output for DXF colorization CLI
description: Ran dxf-colorize --help to inspect tool usage and options
resource: agentmemory://observation/obs_mulodcoh_047a8550df95
tags: ["DXF entity colorization", "ezdxf", "matplotlib", "pyenv 3.13.2", "commandrun"]
timestamp: 2026-09-28T20:03:23.624054+00:00
source: agentmemory
session_id: 20260928_142501_d2d441
importance: 3
confidence: 1
---
# Summary

The user inspected the help text for dxf-colorize, a Python CLI utility that colorizes DXF drawings without modifying the source. It flattens splines/polylines to polygons, computes area and centroid, detects a background frame, assigns colors by selected mode, and writes colorized DXF plus PNG/PDF preview outputs next to the source file.

## Facts
- dxf-colorize assigns per-shape colors to DXF entities (closed/open SPLINE, LWPOLYLINE, POLYLINE) for UV printing, plotting, or CAD color work
- Tool is non-destructive; source file is never modified, outputs are new <base>_colorized.* variants
- Modes: unique (default, golden-angle hues), palette (fixed 16-color cycle, avoids touching shapes sharing color), size (plasma by size), gradient (viridis by x+y), random (shuffled pastel)
- Outputs include <base>_colorized.dxf with true colors, optional <base>_print.png/pdf with filled shapes, and <base>_preview.png outline render
- --hatch option adds solid HATCH fills to the colorized DXF for CAD viewers
- Dependencies: python3 with ezdxf, matplotlib, numpy, pillow; tested with pyenv 3.13.2
- PNG output is verified by counting distinct fill colors

## Concepts
- DXF entity colorization
- ezdxf
- matplotlib
- pyenv 3.13.2

_Importance: 3 · Confidence: 1_
