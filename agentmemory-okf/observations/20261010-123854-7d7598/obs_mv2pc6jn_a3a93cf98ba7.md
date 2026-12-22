---
type: CommandRun
title: Extracted slicer config from Stack.3mf metadata
description: Python script read Metadata/Slic3r_PE.config from the 3MF zip and printed matching slicer settings
resource: agentmemory://observation/obs_mv2pc6jn_a3a93cf98ba7
tags: ["3MF file format", "Slic3r PrusaSlicer configuration", "3D printing slicer settings", "commandrun"]
timestamp: 2026-10-10T18:02:33.632669+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

A terminal Python script opened the 3MF archive at /Volumes/projects/Multiboard/Stack.3mf, decoded the embedded Slic3r PrusaSlicer config, and printed the lines relevant to print settings. The extracted configuration reveals a 0.6 mm nozzle, 0.2 mm layer height, 15% grid infill, 3 perimeters, PETG/PLA filament mix, and support material enabled, useful for understanding how the model was sliced.

## Facts
- Command read /Volumes/projects/Multiboard/Stack.3mf via zipfile and extracted Metadata/Slic3r_PE.config
- Filtered lines matching seam, support_material, ironing, spiral, brim, fill_density, layer_height, perimeters, nozzle_diameter, filament_type, slicing_mode, complete_objects
- Key settings: layer_height = 0.2, first_layer_height = 0.2, nozzle_diameter = 0.6 (x5), perimeters = 3, fill_density = 15%, fill_pattern = grid
- filament_type = PETG;PLA;PLA;PETG;PLA; slicing_mode = regular; spiral_vase = 0; support_material = 1
- Output filename format: {input_filename_base}_0.6n_{layer_height}mm_{printing_filament_types}_XLIS_{print_time}.gcode
- Command exited with code 0, no error

## Concepts
- 3MF file format
- Slic3r PrusaSlicer configuration
- 3D printing slicer settings

## Files
- `/Volumes/projects/Multiboard/Stack.3mf`

_Importance: 5 · Confidence: 1_
