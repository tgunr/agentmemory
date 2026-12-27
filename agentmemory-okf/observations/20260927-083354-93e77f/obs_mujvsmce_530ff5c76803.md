---
type: FileRead
title: Viewed dxf-colorize skill documentation
description: Skill for colorizing DXF shapes for UV print, plotting, and CAD viewing
resource: agentmemory://observation/obs_mujvsmce_530ff5c76803
tags: ["DXF colorization", "UV printing", "graph coloring", "SOLID HATCH", "CAD plotting", "fileread"]
timestamp: 2026-09-27T13:55:40.954931+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 4
confidence: 1
---
# Summary

The skill documents a non-destructive DXF colorization tool with multiple coloring modes and optional hatch fills. It includes adjacency rules for palette coloring, rendering order, output file conventions, and practical pitfalls learned during use.

## Facts
- CLI is /Users/davec/usr/bin/dxf-colorize, symlinked as ~/bin/dxf-colorize and on PATH.
- Requires Python 3 plus ezdxf, matplotlib, numpy, pillow; scipy is optional for faster adjacency.
- Modes: unique (default), palette, size, gradient, random; --hatch adds SOLID HATCH fills.
- Palette mode graph-colors touching shapes using outline-distance adjacency under 0.6% of drawing extent.
- Source DXF is never modified; outputs are <base>_colorized.dxf, <base>_print.png, <base>_print.pdf, and <base>_preview.png.
- Gotchas include nested-shape mask overlap issues, false positives from intersects_path, background frame exclusion, and Pillow API changes.

## Concepts
- DXF colorization
- UV printing
- graph coloring
- SOLID HATCH
- CAD plotting

## Files
- `/Users/davec/.hermes/skills/dxf-colorize/SKILL.md`

_Importance: 4 · Confidence: 1_
