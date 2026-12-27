---
type: discovery
title: View dxf-colorize skill documentation
description: Skill view for dxf-colorize DXF colorization CLI
resource: agentmemory://observation/obs_mummev1d_d341c52070b9
tags: ["dxf-colorize", "DXF colorization", "uv-printing", "CLI tool", "discovery"]
timestamp: 2026-09-29T11:56:21.022140+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 3
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the dxf-colorize skill documentation. The skill describes a CLI tool for assigning per-shape colors to DXF drawings for UV printing, pen plotting, and CAD viewing, with multiple color modes and adjacency-aware palette coloring.

## Facts
- Skill name: dxf-colorize, version 1.0, author davec, license MIT
- CLI at /Users/davec/usr/bin/dxf-colorize (symlinked ~/bin/dxf-colorize), Python 3 + ezdxf, matplotlib, numpy, pillow
- Non-destructive: outputs <base>_colorized.dxf, _print.png, _print.pdf, _preview.png; source never modified
- Modes: unique (default), palette, size, gradient, ramp, random, solid, outline; supports --hatch for SOLID HATCH fills
- Tags: dxf, cad, uv-printing, color, plotting; related skills: openscad-printable, dxf-vector-files

## Concepts
- dxf-colorize
- DXF colorization
- uv-printing
- CLI tool

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 3 · Confidence: 1_
