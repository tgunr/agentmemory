---
type: FileRead
title: Viewed dxf-colorize skill definition
description: skill_view tool retrieved documentation for the dxf-colorize skill
resource: agentmemory://observation/obs_muputwid_dddfd541b002
tags: ["DXF colorization", "UV printing", "ezdxf", "CAD file processing", "fileread"]
timestamp: 2026-10-01T18:15:18.225955+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

The agent viewed the dxf-colorize skill documentation via the skill_view tool. The skill provides a CLI tool for colorizing DXF shapes for UV printing, pen plotting, and CAD viewing, with multiple coloring modes and non-destructive output generation.

## Facts
- Skill name: dxf-colorize, version 1.0, author davec, license MIT
- CLI at /Users/davec/usr/bin/dxf-colorize (symlinked as ~/bin/dxf-colorize, on PATH)
- Dependencies: Python 3 + ezdxf, matplotlib, numpy, pillow (scipy optional for faster adjacency)
- Modes: unique (default), palette, size, viridis, ramp, random, solid, outline
- Non-destructive outputs: <base>_colorized.dxf, <base>_print.png, <base>_print.pdf, <base>_preview.png
- Tags: dxf, cad, uv-printing, color, plotting
- Related skills: openscad-printable, dxf-vector-files
- Palette mode uses KD-tree adjacency so touching shapes never share a color; --hatch adds SOLID HATCH fills

## Concepts
- DXF colorization
- UV printing
- ezdxf
- CAD file processing

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 3 · Confidence: 1_
