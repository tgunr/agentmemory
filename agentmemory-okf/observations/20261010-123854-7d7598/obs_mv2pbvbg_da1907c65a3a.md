---
type: CommandRun
title: Extracted print settings from PrusaSlicer 3MF project files
description: Python script parsed ZIP-based 3MF archives to read Slic3r PE INI and PrusaSlicer3_project.json configs
resource: agentmemory://observation/obs_mv2pbvbg_da1907c65a3a
tags: ["3MF archive", "PrusaSlicer project config", "3D printing slicer settings", "Slic3r PE INI", "commandrun"]
timestamp: 2026-10-10T18:02:19.080255+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

A Python script was executed to inspect three PrusaSlicer 3MF archive files for slicing configuration. It parsed INI metadata from Stack.3mf (no relevant keys) and JSON project configs from Multiboard.3mf and a demo pack file, revealing detailed print, filament, and printer settings including layer heights, speeds, filament types/temperatures, and object-level overrides. This establishes the baseline print configuration used across the Multiboard project files.

## Facts
- Command: python3 heredoc script scanning /Volumes/projects/Multiboard for 3MF config data
- Stack.3mf Metadata/Slic3r_PE.config: 379 lines, no matching print setting keys found
- Multiboard.3mf: layer_height=0.2, first_layer_height=0.2, perimeters=2, top_solid_layers=5, bottom_solid_layers=4
- Multiboard.3mf: fill_density=15% grid, support_material=enforcers_only threshold=40, brim=no_brim width=5.0, seam=aligned
- Multiboard.3mf speeds: perimeter=170, external_perimeter=170, infill=200, support=110, bridge=50, first_layer=40, max_volumetric=0
- Multiboard.3mf filaments: 5 entries [PLA x3, PETG x2], temps PLA 225/230 bed 60, PETG 245/245 bed 80, diameter 1.75
- Multiboard.3mf printer: XL5IS, bed 360x360, max height 360, gcode_flavor=marlin2, nozzle_diameter not printed
- Multiboard.3mf objects: 30 objects, 29 default extruder 0, one object overrides perimeters=3 seam_position=random
- Demo Pack Parts 2 - Plate 3.3mf: same base settings as Multiboard.3mf (output truncated)

## Concepts
- 3MF archive
- PrusaSlicer project config
- 3D printing slicer settings
- Slic3r PE INI

## Files
- `/Volumes/projects/Multiboard/Stack.3mf`
- `/Volumes/projects/Multiboard/Multiboard.3mf`
- `/Volumes/projects/Multiboard/Multiboard_Demo_Pack_(FREE)/Demo Pack Parts 2 - Plate 3.3mf`

_Importance: 5 · Confidence: 1_
