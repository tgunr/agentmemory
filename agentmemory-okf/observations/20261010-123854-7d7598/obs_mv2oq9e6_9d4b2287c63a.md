---
type: CommandRun
title: Inspect PrusaSlicer project JSON configuration
description: Python script parsed /tmp/ps_alpha12/PrusaSlicer3_project.json to dump settings and objects
resource: agentmemory://observation/obs_mv2oq9e6_9d4b2287c63a
tags: ["PrusaSlicer project JSON", "slicer configuration", "MK4 printer settings", "PrusaSlicer projekt JSON", "commandrun"]
timestamp: 2026-10-10T17:45:30.891305+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

A Python one-liner loaded the PrusaSlicer project JSON and inspected its config container, revealing print, filament, and printer settings along with the referenced STL object. This matters because it captures the full slicer configuration (MK4, PLA, 0.2mm layer height, 15% infill) needed to reproduce or migrate the print job.

## Facts
- print_settings has 222 keys; filament_settings has 68 keys; printer_settings has 65 keys
- layer_height = 0.2; perimeters = 2; fill_density = 15%; fill_pattern = grid
- top_solid_layers = 5; bottom_solid_layers = 3; seam_position = aligned; spiral_vase = False
- brim_type = no_brim; brim_width = 5.0; support_material_buildplate_only = False
- filament: type PLA, vendor Prusa Polymers, temperature 225/230 first layer, bed 60C, diameter 1.75mm, extrusion_multiplier 1.0
- printer_model = MK4; printer_technology = FFF; gcode_flavor = marlin2; max_print_height = 220.0
- bed_shape = [[0,0],[250,0],[250,210],[0,210]] mm
- Object id 3 references STL /Volumes/projects/Multiboard/8x8 MU - MultiBoard Octagon Plate.stl
- found keys printer_model and printer_variant in JSON; preset_name not present in print_settings
- Command exited with code 0; no errors

## Concepts
- PrusaSlicer project JSON
- slicer configuration
- MK4 printer settings
- PrusaSlicer projekt JSON

## Files
- `/tmp/ps_alpha12/PrusaSlicer3_project.json`

_Importance: 5 · Confidence: 1_
