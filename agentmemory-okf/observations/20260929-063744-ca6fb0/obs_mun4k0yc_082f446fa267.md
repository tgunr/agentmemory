---
type: Search
title: dxf-colorize skill documentation viewed
description: skill_view for dxf-colorize: DXF shape colorization for UV printing
resource: agentmemory://observation/obs_mun4k0yc_082f446fa267
tags: ["DXF colorization", "ezdxf", "UV printing", "graph coloring adjacency", "search"]
timestamp: 2026-09-29T20:24:15.057747+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 3
confidence: 1
---
# Summary

Viewed the dxf-colorize skill documentation, a Python CLI tool for assigning per-shape colors to DXF drawings for UV printing, pen plotting, and laser work. It supports multiple coloring modes, graph-based adjacency coloring so touching shapes never share a color, optional SOLID HATCH fills, and non-destructive output generation.

## Facts
- Skill name: dxf-colorize, version 1.0, author davec, license MIT
- CLI at /Users/davec/usr/bin/dxf-colorize (symlinked as ~/bin/dxf-colorize, on PATH)
- Dependencies: Python 3, ezdxf, matplotlib, numpy, pillow; scipy optional for faster adjacency
- Non-destructive: outputs _colorized.dxf, _print.png, _print.pdf, _preview.png next to source or in --outdir
- Modes: unique (default, golden-angle hues), palette (graph-colored 16-color cycle), size/viridis, ramp, random, solid (#FF3355 default), outline (PNG-only)
- Adjacency: KD-tree on subsampled boundary points, shapes closer than 0.6% of drawing extent count as touching
- --hatch adds SOLID HATCH fills so colorized DXF shows filled in CAD viewers
- Related skills: openscad-printable, dxf-vector-files; tags: dxf, cad, uv-printing, color, plotting

## Concepts
- DXF colorization
- ezdxf
- UV printing
- graph coloring adjacency

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 3 · Confidence: 1_
