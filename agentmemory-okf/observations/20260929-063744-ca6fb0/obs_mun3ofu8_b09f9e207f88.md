---
type: CommandRun
title: dxf-colorize CLI testing across multiple modes
description: Tested viridis, solid, outline modes and rejection of deprecated gradient mode
resource: agentmemory://observation/obs_mun3ofu8_b09f9e207f88
tags: ["dxf-colorize", "DXF colorization", "CLI modes", "commandrun"]
timestamp: 2026-09-29T19:59:41.357122+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

Ran dxf-colorize against a sample DXF file to verify CLI behavior across coloring modes. Viridis produced a gradient of ~98 colors, solid/outline modes collapsed to a single color, and the deprecated 'gradient' mode was correctly rejected with exit code 2 and a clear error listing valid choices.

## Facts
- Input DXF: /Users/davec/Desktop/DXF/Document.dxf; output dir: /tmp/dxf-colorize-test
- viridis mode: 115 shapes (110 fillable) -> 98 distinct colors; 1999 distinct fill colors in print PNG
- solid --color #00E5FF: 1 distinct color; --solid-color alias #FF3355: 1 distinct color
- outline --color hotpink: 1 distinct color
- --mode gradient rejected with exit=2; valid choices: unique, palette, size, viridis, ramp, random, solid, outline
- --color without --mode still works (unique default, --color unused); help_ok

## Concepts
- dxf-colorize
- DXF colorization
- CLI modes

## Files
- `/tmp/dxf-colorize-test/Document_colorized.dxf`
- `/tmp/dxf-colorize-test/grad.err`

_Importance: 5 · Confidence: 1_
