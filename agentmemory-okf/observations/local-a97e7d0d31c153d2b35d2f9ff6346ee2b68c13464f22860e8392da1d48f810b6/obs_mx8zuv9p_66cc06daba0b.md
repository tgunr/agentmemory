---
type: discovery
title: dxf-colorize skill definition retrieved
description: CLI tool for colorizing DXF shapes for UV print/plotting/CAD viewing
resource: agentmemory://observation/obs_mx8zuv9p_66cc06daba0b
tags: ["DXF colorization", "UV printing", "graph coloring", "spatial gradient ramp", "SOLID HATCH fills", "mirror symmetry detection", "discovery"]
timestamp: 2026-12-04T13:03:03.373677+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 4
confidence: 1
---
# Summary

The skill_view call retrieved the full dxf-colorize skill, a CLI tool for assigning per-shape colors to DXF drawings for UV printing, pen plotting, laser work, and CAD viewing. It supports eight colorization modes, non-destructive output alongside the source, optional SOLID HATCH fills, palette/ramp/symmetry options, and graph-coloring adjacency logic to keep touching shapes distinct.

## Facts
- Skill name: dxf-colorize, version 1.0, author davec, MIT license
- Tags: dxf, cad, uv-printing, color, plotting; related skills: openscad-printable, dxf-vector-files
- CLI path: /Users/davec/usr/bin/dxf-colorize (symlinked as ~/bin/dxf-colorize, on PATH)
- Dependencies: Python 3 + ezdxf, matplotlib, numpy, pillow (scipy optional, faster adjacency)
- Non-destructive: source file never modified; outputs next to source (or --outdir): _colorized.dxf, _print.png, _print.pdf, _preview.png
- Modes: unique (default), palette, size, viridis, ramp, random, solid, outline
- unique: distinct vibrant colors via golden-angle hues per shape
- palette: fixed vibrant 16-color palette with graph-coloring so touching shapes never share a color
- size/viridis: plasma/viridis colormaps by area/position
- ramp: spatial gradient through --ramp-colors stops (default indigo→azure→aqua); --ramp-rate PCT controls transition curve; --symmetrical detects mirror-symmetry axis and sweeps each side independently
- solid: every shape one --color (default #FF3355)
- outline: PNG-only render (dark #0D1117 bg, cyan #00E6D2 lines) to _outline.png; no print PNG/PDF
- --hatch: adds SOLID HATCH fills so colorized DXF shows filled shapes in CAD viewers
- --palette accepts comma hex list or text file (one hex per line); any hex or CSS color name works wherever colors accepted
- --color-names prints built-in palette or all 148 CSS color names with swatches
- Adjacency (palette mode): outlines closer than 0.6% of drawing extent = "touching" via KD-tree on subsampled boundary points (scipy when available)
- Graph-coloring assigns big→small; each shape takes least-used palette color not used by a neighbor; falls back to k%P when graph saturates

## Concepts
- DXF colorization
- UV printing
- graph coloring
- spatial gradient ramp
- SOLID HATCH fills
- mirror symmetry detection

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 4 · Confidence: 1_
