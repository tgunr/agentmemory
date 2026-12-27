---
type: discovery
title: dxf-colorize skill viewed
description: Loaded skill documentation for DXF colorization CLI and workflow
resource: agentmemory://observation/obs_mujv1atl_77c24e2d6de4
tags: ["DXF colorization", "UV printing", "graph coloring", "SOLID HATCH", "outline-distance adjacency", "discovery"]
timestamp: 2026-09-27T13:34:26.311592+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 5
confidence: 1
---
# Summary

The skill documents a DXF colorization tool for UV printing and related plotting/CAD workflows. It defines CLI modes, non-destructive output files, adjacency behavior, hatch support, and several implementation pitfalls.

## Facts
- Skill name: dxf-colorize; path: /Users/davec/.hermes/skills/dxf-colorize/SKILL.md
- CLI is /Users/davec/usr/bin/dxf-colorize, symlinked as ~/bin/dxf-colorize and on PATH
- Requires Python 3 with ezdxf, matplotlib, numpy, pillow; scipy optional for faster adjacency
- Non-destructive: source DXF is never modified
- Outputs next to source or --outdir: base_colorized.dxf, base_print.png, base_print.pdf, base_preview.png
- Modes: unique (default), palette, size, gradient, random
- Palette mode graph-colors touching shapes so neighbors do not share colors; outlines within 0.6% of drawing extent are considered touching
- --hatch adds SOLID HATCH fills for CAD viewers
- Gotchas include nested-shape adjacency must use outline-distance not raster masks, full-frame outlines are excluded from fills, and verify shebang after patching scripts

## Concepts
- DXF colorization
- UV printing
- graph coloring
- SOLID HATCH
- outline-distance adjacency

## Files
- `/Users/davec/.hermes/skills/dxf-colorize/SKILL.md`

_Importance: 5 · Confidence: 1_
