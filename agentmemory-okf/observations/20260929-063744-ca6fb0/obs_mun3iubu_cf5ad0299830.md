---
type: Search
title: DXF colorize skill documentation defines gradient and solid-color options
description: Searched SKILL.md for gradient|solid-color|solid_color patterns
resource: agentmemory://observation/obs_mun3iubu_cf5ad0299830
tags: ["DXF colorize CLI", "gradient/ramp colormaps", "solid-color hex option", "CSS color name resolution", "search"]
timestamp: 2026-09-29T19:55:20.198828+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

Searched the dxf-colorize skill documentation for gradient and solid-color references. The SKILL.md file documents command-line options for colorizing DXF drawings, including gradient/ramp modes with colormaps, solid-color mode with hex defaults, palette support, and CSS color name resolution across 148 named colors.

## Facts
- Search performed in /Users/davec/.hermes/skills/dxf-colorize for pattern gradient|solid-color|solid_color
- 6 matches found, all in SKILL.md
- CLI accepts --mode unique|palette|size|gradient|ramp|random
- --solid-color takes a hex value, default #FF3355
- size/gradient modes use plasma/viridis colormaps by area/position
- ramp mode uses --ramp-colors stops with default indigo→azure→aqua and --ramp-rate PCT controlling transition point via t = g^(rate/50)
- --palette accepts comma hex list or text file with one hex per line; CSS color names work wherever color is accepted
- --color-names prints built-in palette or all 148 CSS color names with swatches

## Concepts
- DXF colorize CLI
- gradient/ramp colormaps
- solid-color hex option
- CSS color name resolution

## Files
- `/Users/davec/.hermes/skills/dxf-colorize/SKILL.md`

_Importance: 4 · Confidence: 1_
