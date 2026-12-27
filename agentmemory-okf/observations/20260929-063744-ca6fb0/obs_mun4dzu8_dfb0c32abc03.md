---
type: FileRead
title: Read dxf-colorize color modes and CLI argument definitions
description: Lines 318-357 of /Users/davec/usr/bin/dxf-colorize (502 total)
resource: agentmemory://observation/obs_mun4dzu8_dfb0c32abc03
tags: ["DXF colorization", "argparse CLI", "matplotlib color parsing", "fileread"]
timestamp: 2026-09-29T20:19:33.677161+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

Inspected the color-generation and argument-parsing section of dxf-colorize. Outline mode tints all items with CYAN_OUTLINE or a user-supplied color, while random mode deterministically assigns from a 12-color pastel palette. The CLI exposes modes and tuning options including palette, ramp, solid/outline color, and output directory.

## Facts
- File is /Users/davec/usr/bin/dxf-colorize (Python CLI, 502 lines)
- outline mode defaults tint to CYAN_OUTLINE; overridden by args.color parsed via matplotlib.colors.to_rgb, converted to 0-255 RGB tuple
- random mode uses 12 fixed pastel hex colors shuffled with random.Random(7), colors repeated modulo n via matplotlib.colors.to_rgb
- main() uses argparse with add_help=False; supports input positional and --mode (choices: unique, palette, size, viridis, ramp, random, solid, outline)
- CLI options: --palette, --ramp-colors, --ramp-rate (default 50.0), --color, --solid-color (hidden alias of --color), --color-names (palette|all), --outdir
- Errors handled via die(); invalid --color raises "invalid --color" message
- Output truncated at line 357; continuation available at offset 358

## Concepts
- DXF colorization
- argparse CLI
- matplotlib color parsing

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 4 · Confidence: 1_
