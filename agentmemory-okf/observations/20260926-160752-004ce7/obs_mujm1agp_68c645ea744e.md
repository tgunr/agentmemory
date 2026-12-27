---
type: Observation
title: dxf-colorize skill documentation viewed
description: CLI tool for per-shape DXF colorization for UV printing
resource: agentmemory://observation/obs_mujm1agp_68c645ea744e
tags: ["DXF colorization", "UV printing", "graph coloring adjacency", "ezdxf", "observation"]
timestamp: 2026-09-27T09:22:29.301565+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 3
confidence: 1
---
# Summary

Viewed the dxf-colorize skill definition documenting a CLI tool that assigns per-shape colors to DXF drawings for UV printing and pen plotting. It supports multiple coloring modes, graph-coloring adjacency to prevent touching shapes sharing colors, non-destructive output generation, and optional SOLID HATCH fills. The doc also lists hard-learned gotchas around nested shapes, adjacency algorithms, and environment-specific pitfalls.

## Facts
- Skill: dxf-colorize v1.0 by davec, MIT license
- Tags: dxf, cad, uv-printing, color, plotting; related skills: openscad-printable, dxf-vector-files
- CLI at /Users/davec/usr/bin/dxf-colorize (symlinked as ~/bin/dxf-colorize, on PATH)
- Requires Python 3 + ezdxf, matplotlib, numpy, pillow; scipy optional for faster adjacency
- Modes: unique (default), palette, size, gradient, random
- Non-destructive outputs: <base>_colorized.dxf, <base>_print.png, <base>_print.pdf, <base>_preview.png
- --hatch adds SOLID HATCH fills so colorized DXF shows filled in CAD viewers
- Palette mode uses KD-tree adjacency at 0.6% of drawing extent; graph-colors so touching shapes never share color
- Gotchas: nested shape mask overlap is wrong adjacency; matplotlib.path.intersects_path false positives on fractals; palette index vs RGB tuple bug; background frame >=95% extents excluded from fills; SSH patch edits can inject banner/CRLFs; Pillow >=14 deprecates Image.getdata
- Skill file: dxf-colorize/SKILL.md; skill dir: /Users/davec/.hermes/skills/dxf-colorize

## Concepts
- DXF colorization
- UV printing
- graph coloring adjacency
- ezdxf

## Files
- `dxf-colorize/SKILL.md`
- `/Users/davec/.hermes/skills/dxf-colorize`

_Importance: 3 · Confidence: 1_
