---
type: conversation
title: dxf-colorize skill definition retrieved
description: Viewed skill metadata and usage for DXF colorization tool
resource: agentmemory://observation/obs_mw6ykt6r_40ba2261d24e
tags: ["DXF colorization", "UV printing", "CAD vector files", "ezdxf", "graph coloring adjacency", "conversation"]
timestamp: 2026-11-07T22:11:59.808276+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 3
confidence: 1
---
# Summary

Viewed the dxf-colorize skill definition, which documents a CLI tool for assigning per-shape colors to DXF drawings for UV printing, pen plotting, and laser work. The tool is non-destructive, supports multiple coloring modes including graph-based palette coloring where touching shapes never share a color, and can emit colorized DXF plus print/preview PNG and PDF outputs.

## Facts
- Skill name: dxf-colorize, version 1.0, author davec, license MIT
- CLI at /Users/davec/usr/bin/dxf-colorize (symlinked as ~/bin/dxf-colorize, on PATH)
- Requires Python 3 + ezdxf, matplotlib, numpy, pillow (scipy optional for faster adjacency)
- Modes: unique, palette, size, viridis, ramp, random, solid, outline
- Outputs: <base>_colorized.dxf, <base>_print.png, <base>_print.pdf, <base>_preview.png; source file never modified
- Tags: dxf, cad, uv-printing, color, plotting; related skills: openscad-printable, dxf-vector-files
- Adjacency uses KD-tree on subsampled boundary points; shapes closer than 0.6% of drawing extent are "touching"
- --hatch adds SOLID HATCH fills so colorized DXF shows filled in CAD viewers

## Concepts
- DXF colorization
- UV printing
- CAD vector files
- ezdxf
- graph coloring adjacency

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 3 · Confidence: 1_
