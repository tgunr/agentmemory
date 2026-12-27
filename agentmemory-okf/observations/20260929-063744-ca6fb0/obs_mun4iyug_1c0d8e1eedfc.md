---
type: CommandRun
title: Inspected dxf-colorize ramp and symmetry docs
description: Post-tool grep of dxf-colorize SKILL.md
resource: agentmemory://observation/obs_mun4iyug_1c0d8e1eedfc
tags: ["DXF colorization", "gradient ramp", "CLI options", "CSS color names", "commandrun"]
timestamp: 2026-09-29T20:23:25.669934+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 2
confidence: 1
---
# Summary

A terminal grep checked the dxf-colorize skill documentation for ramp and symmetry behavior. The returned output documents ramp gradients, palette inputs, and CSS color-name support, but provided no symmetry-specific details. This is useful for correctly using the CLI’s gradient and color options.

## Facts
- The grep searched /Users/davec/.hermes/skills/dxf-colorize/SKILL.md for ramp and symmetr and returned matches on lines 27, 30, 37, and 41; no symmetr match lines appeared in the output.
- dxf-colorize usage supports --mode unique|palette|size|viridis|ramp|random, with optional --ramp-colors "#hex,#hex,.." and --ramp-rate PCT.
- ramp mode applies a spatial gradient through --ramp-colors stops, defaulting to indigo→azure→aqua across the drawing; --ramp-rate PCT sets where the gradient is 50% transitioned using t = g^(rate/50), so 50 is linear, 25 is front-loaded into the first quarter, and 75 is back-loaded.
- --palette accepts a comma-separated hex list or a text file with one hex per line; hex or CSS color names are accepted for --palette, --ramp-colors, and --color.
- --color-names prints the built-in default palette, or --color-names all lists all 148 CSS color names with swatches.

## Concepts
- DXF colorization
- gradient ramp
- CLI options
- CSS color names

## Files
- `/Users/davec/.hermes/skills/dxf-colorize/SKILL.md`

_Importance: 2 · Confidence: 1_
