---
type: CommandRun
title: Inspected PrusaSlicer 3MF project metadata
description: Python script read /tmp/ps_probe/stack_v3.3mf and parsed Metadata/PrusaSlicer3_project.json
resource: agentmemory://observation/obs_mv2qhhpi_fe51c2b9efd8
tags: ["PrusaSlicer 3MF metadata", "multi-material filament configuration", "3D printing slicer project inspection", "commandrun"]
timestamp: 2026-10-10T18:34:40.994559+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 4
confidence: 1
---
# Summary

An inspection command was run to extract slicer project configuration from a 3MF archive. The output reveals a multi-material PrusaSlicer project configured for an XL5IS printer with five filament slots and object assigned to extruder 5, useful for understanding the print stack configuration.

## Facts
- Opened /tmp/ps_probe/stack_v3.3mf with zipfile and parsed Metadata/PrusaSlicer3_project.json
- Object id 3 has extruder 5, wipe_into_objects False, and 1 volume
- Printer settings: model XL5IS, variant 0.6, bed_shape 360x360, max_print_height 360.0, single_extruder_multi_material False, nozzle_diameter None
- Filament settings contain 5 entries: types PETG, PLA, PLA, PETG, PLA; all colours #FF8000; vendor Overture (truncated)
- Filament arrays (length 5) include bed_temperature, temperatures, speeds, diameters 1.75, density, cost, volumetric speed, and multitool ramming settings

## Concepts
- PrusaSlicer 3MF metadata
- multi-material filament configuration
- 3D printing slicer project inspection

## Files
- `/tmp/ps_probe/stack_v3.3mf`

_Importance: 4 · Confidence: 1_
