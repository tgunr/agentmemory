---
type: discovery
title: dxf-colorize skill retrieved via skill_view
description: Python CLI for colorizing DXF shapes for UV printing and CAD viewers
resource: agentmemory://observation/obs_muldoaof_9ed208546be9
tags: ["dxf-colorize", "UV printing", "graph coloring adjacency", "ezdxf", "discovery"]
timestamp: 2026-09-28T15:03:58.475579+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the full dxf-colorize skill definition, a Python CLI for assigning per-shape colors to DXF drawings for UV printing, pen plotting, and laser work. It supports multiple coloring modes, graph-coloring adjacency via KD-tree on boundary points, optional solid hatch fills, and produces colorized DXF plus print/preview PNG and PDF outputs without modifying the source file.

## Facts
- Skill name: dxf-colorize, version 1.0, author davec, license MIT
- CLI at /Users/davec/usr/bin/dxf-colorize, symlinked as ~/bin/dxf-colorize, on PATH
- Skill directory: /Users/davec/.hermes/skills/dxf-colorize, SKILL.md at dxf-colorize/SKILL.md
- Dependencies: Python 3, ezdxf, matplotlib, numpy, pillow; scipy optional for faster adjacency
- Modes: unique (default), palette, size, gradient, random; --palette accepts hex list or file
- Non-destructive outputs: <base>_colorized.dxf, _print.png, _print.pdf, _preview.png
- Palette mode uses KD-tree adjacency; touching shapes never share a color; --hatch adds SOLID HATCH fills

## Concepts
- dxf-colorize
- UV printing
- graph coloring adjacency
- ezdxf

## Files
- `/Users/davec/.hermes/skills/dxf-colorize/SKILL.md`
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 4 · Confidence: 1_
