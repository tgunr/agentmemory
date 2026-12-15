---
type: CommandRun
title: Modify 3MF file metadata via Python
description: Injecting specific filament and slicing settings into a 3MF archive
resource: agentmemory://observation/obs_mv2q7rfy_ad10bdbca49e
tags: ["3MF file manipulation", "Slic3r configuration", "Multi-material slicing", "Regex configuration editing", "commandrun"]
timestamp: 2026-10-10T18:27:07.050103+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

A Python script was executed to programmatically edit the internal configuration file of a 3MF 3D model. This allows for bulk modification of slicing parameters like filament types and perimeters without manual slicer interaction.

## Facts
- Target file: /Volumes/projects/Multiboard/Stack.3mf
- Output file: /Volumes/projects/Multiboard/Stack_3perim_random_petg3.3mf
- Modified 'Metadata/Slic3r_PE.config' within the 3MF zip
- Settings changed: filament_type (4x PETG, 1x PLA), filament_settings_id, perimeters (3), seam_position (random), support_material (0), layer_height (0.2), fill_density (15%)
- Validated nozzle_diameter is set to 0.6 for all extruders

## Concepts
- 3MF file manipulation
- Slic3r configuration
- Multi-material slicing
- Regex configuration editing

## Files
- `/Volumes/projects/Multiboard/Stack.3mf`
- `/Volumes/projects/Multiboard/Stack_3perim_random_petg3.3mf`

_Importance: 5 · Confidence: 1_
