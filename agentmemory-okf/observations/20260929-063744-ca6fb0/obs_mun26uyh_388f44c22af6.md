---
type: discovery
title: dxf-colorize skill viewed
description: skill_view for dxf-colorize skill
resource: agentmemory://observation/obs_mun26uyh_388f44c22af6
tags: ["DXF colorization", "UV printing", "CAD plotting", "graph coloring adjacency", "ezdxf", "matplotlib", "discovery"]
timestamp: 2026-09-29T19:18:01.528383+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

Viewed the dxf-colorize skill documentation describing a CLI tool for per-shape DXF colorization for UV printing, pen plotting, and laser work. The tool supports multiple coloring modes, graph-color adjacency for touching shapes, optional hatch fills, and various output formats while keeping source files unmodified.

## Facts
- CLI at /Users/davec/usr/bin/dxf-colorize, symlinked as ~/bin/dxf-colorize on PATH
- Python 3 dependencies: ezdxf, matplotlib, numpy, pillow; scipy optional for faster adjacency
- Non-destructive outputs: <base>_colorized.dxf, <base>_print.png, <base>_print.pdf, <base>_preview.png
- Modes: unique, palette, size, gradient, ramp, solid, outline; supports --hatch for SOLID HATCH fills
- Palette adjacency uses KD-tree on subsampled boundary points, 0.6% extent threshold, scipy when available
- Gotchas: nested shapes break raster-mask adjacency; matplotlib.path.intersects_path false positives on fractals; palette indices vs RGB tuple confusion bug; 95% extent outline treated as background frame

## Concepts
- DXF colorization
- UV printing
- CAD plotting
- graph coloring adjacency
- ezdxf
- matplotlib

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 5 · Confidence: 1_
