---
type: CommandRun
title: Extracted Slic3r PE config from Stack.3mf
description: Python script parsed 3MF metadata to reveal 3D printing slicer settings
resource: agentmemory://observation/obs_mv2plohi_6c33fddec4eb
tags: ["3MF file format", "Slic3r PE config", "3D printing slicer settings", "multi-material printing", "commandrun"]
timestamp: 2026-10-10T18:09:56.786784+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 4
confidence: 1
---
# Summary

A Python one-liner opened the 3MF archive at /Volumes/projects/Multiboard/Stack.3mf, read the embedded Slic3r PE config, and printed key slicer parameters. The output shows a multi-material PETG/PLA print with 0.6mm nozzles, 0.2mm layer height, 15% infill, random seams, enabled supports with auto-disabled, and ironing turned off. This captures the exact print profile used for the model.

## Facts
- Source file: /Volumes/projects/Multiboard/Stack.3mf
- Config path inside archive: Metadata/Slic3r_PE.config
- filament_type: PETG;PLA;PLA;PETG;PLA across 5 extruders
- nozzle_diameter: 0.6,0.6,0.6,0.6,0.6
- layer_height: 0.2, perimeters: 3, fill_density: 15%
- seam_position: random, support_material: 1, support_material_auto: 0
- ironing: 0 (disabled), brim_type: outer_only
- filament_settings_id includes Overture PETG @XL 0.6 and Breakaway PLA @XL 0.6

## Concepts
- 3MF file format
- Slic3r PE config
- 3D printing slicer settings
- multi-material printing

## Files
- `/Volumes/projects/Multiboard/Stack.3mf`

_Importance: 4 · Confidence: 1_
