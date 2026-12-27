---
type: CommandRun
title: Extracted multi-extruder metadata from G-code file
description: grep commands on /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
resource: agentmemory://observation/obs_mupt3t7s_d5f70f7abab2
tags: ["G-code metadata extraction", "multi-material 3D printing", "grep command", "commandrun"]
timestamp: 2026-10-01T17:27:01.286204+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 2
confidence: 1
---
# Summary

Ran four grep commands to read header metadata comments from a multi-material G-code file. The file defines 5 extruders alternating between PETG and PLA filaments, with nozzle temperatures of 230-240°C, distinct hex colour assignments per extruder, and uniform 0.6mm nozzles.

## Facts
- filament_type = PETG;PLA;PLA;PETG;PETG (5 extruders)
- temperature = 240,230,230,240,240
- extruder_colour = #FF8000;#DB5182;#3EC0FF;#FF4F4F;#FBEB7D
- nozzle_diameter = 0.6,0.6,0.6,0.6,0.6
- All four grep commands exited with code 0

## Concepts
- G-code metadata extraction
- multi-material 3D printing
- grep command

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 2 · Confidence: 1_
