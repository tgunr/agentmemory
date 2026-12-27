---
type: FileRead
title: Read color mode functions in dxf-colorize
description: Lines 283-327 of 502 showing colormap implementations
resource: agentmemory://observation/obs_mun41p44_d85da57d6f76
tags: ["matplotlib colormaps", "color mapping modes", "Python script", "fileread"]
timestamp: 2026-09-29T20:09:59.906383+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 3
confidence: 1
---
# Summary

Read a section of the dxf-colorize Python script showing color mapping mode implementations. The file assigns RGB colors to drawing items using matplotlib colormaps, supporting plasma, viridis, ramp, solid, and outline modes. Output was truncated at line 327 of 502 total lines.

## Facts
- File path: /Users/davec/usr/bin/dxf-colorize
- Total lines: 502, file size: 22648 bytes
- Read lines 283-327, truncated; hint says use offset=328 to continue
- Implemented modes: plasma, viridis, ramp, solid, outline
- Plasma/viridis use matplotlib.colormaps and normalize diagonal position
- Ramp mode supports --ramp-colors and --ramp-rate (0-100, default 50)
- Solid mode defaults to #FF3355, supports --color argument
- Outline mode defaults to CYAN_OUTLINE, supports --color argument

## Concepts
- matplotlib colormaps
- color mapping modes
- Python script

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 3 · Confidence: 1_
