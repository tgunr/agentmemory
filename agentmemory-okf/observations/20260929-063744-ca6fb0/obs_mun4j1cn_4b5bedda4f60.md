---
type: FileRead
title: dxf-colorize CLI usage and color mode reference
description: Read lines 27-40 of the dxf-colorize SKILL.md documenting CLI flags and colorization modes
resource: agentmemory://observation/obs_mun4j1cn_4b5bedda4f60
tags: ["DXF colorization", "CLI tool usage", "golden-angle hue distribution", "colormaps (plasma/viridis)", "spatial gradient ramp", "SOLID HATCH fills in CAD", "fileread"]
timestamp: 2026-09-29T20:23:28.917144+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 2
confidence: 1
---
# Summary

Read the dxf-colorize skill documentation to understand the CLI syntax and semantics of its colorization modes. The details matter because mode choice and ramp rate affect output appearance and print/CAD compatibility.

## Facts
- CLI: dxf-colorize <input.dxf> with modes unique (default), palette, size, viridis, ramp, random, solid, outline
- Options include --palette (hex list or palette.txt), --ramp-colors, --ramp-rate PCT, --color, --color-names [palette|all], --outdir DIR, and --hatch
- unique mode (default) gives every shape a distinct vibrant color using golden-angle hues, for per-shape uniqueness on UV printers
- palette mode cycles a fixed vibrant 16-color palette and graph-colors so touching shapes never share a color
- size and viridis modes apply plasma/viridis colormaps by area or position
- ramp mode creates a spatial gradient through --ramp-colors stops (default indigo→azure→aqua) across the drawing; --ramp-rate PCT sets the 50% transition point via t = g^(rate/50), where 50 is linear, 25 is front-loaded into the first quarter, and 75 is back-loaded
- solid mode makes every shape one --color, default #FF3355
- outline mode is PNG-only with dark #0D1117 background and cyan-tinted #00E6D2 lines (overridable via --color), writing <base>_outline.png; it produces no print PNG/PDF, and the DXF keeps the outline tint as true colors
- --hatch adds SOLID HATCH fills so the colorized DXF shows filled shapes in CAD viewers, since DXF outlines otherwise only carry color and fills are a render artifact

## Concepts
- DXF colorization
- CLI tool usage
- golden-angle hue distribution
- colormaps (plasma/viridis)
- spatial gradient ramp
- SOLID HATCH fills in CAD

## Files
- `/Users/davec/.hermes/skills/dxf-colorize/SKILL.md`

_Importance: 2 · Confidence: 1_
