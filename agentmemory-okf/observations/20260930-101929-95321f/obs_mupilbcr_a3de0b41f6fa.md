---
type: CommandRun
title: Inspected multi-extruder G-code config in input.gcode
description: Ran grep in /tmp/multiboard for printer/filament/toolchange/temperature config lines
resource: agentmemory://observation/obs_mupilbcr_a3de0b41f6fa
tags: ["G-code inspection", "multi-extruder 3D printing", "PrusaSlicer config", "commandrun"]
timestamp: 2026-10-01T12:32:42.168269+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

Ran a terminal grep command to extract printer, extruder, filament, toolchange, and temperature configuration comments from input.gcode in /tmp/multiboard. The gcode contains a 5-extruder/multitool configuration with filament usage statistics, estimated print times, and per-extruder color/diameter/retraction settings. Output was truncated, so not all config lines were captured.

## Facts
- Working directory: /tmp/multiboard; target file: input.gcode
- Five extruders/filaments configured (all config lists have 5 comma-separated values)
- Filament used: 940.97 mm, 2.26 cm3, 2.87 g; total cost 0.08
- Estimated print time: 17m 38s normal, 18m 38s silent; first layer 22s/24s
- extruder_colour = #FF8000;#DB5182;#3EC0FF;#FF4F4F;#FBEB7D (line 48123)
- filament_colour all #FF8000; filament_diameter all 1.75 (lines 48131-48138)
- cooling_tube_length = 5; cooling_tube_retraction = 91.5 (lines 48095-48096)
- extruder_clearance_height = 21; extruder_clearance_radius = 67 (lines 48121-48122)
- Purge initial tool at line 2303; purge move G0 E30 X320 Z0.2 at line 2312
- Output truncated after line 48165 (filament_retract_seam_gap_dist)

## Concepts
- G-code inspection
- multi-extruder 3D printing
- PrusaSlicer config

## Files
- `/tmp/multiboard/input.gcode`

_Importance: 4 · Confidence: 1_
