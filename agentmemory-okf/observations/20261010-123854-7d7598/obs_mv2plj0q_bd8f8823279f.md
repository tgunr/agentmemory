---
type: CommandRun
title: Extracted slicer config from Stack.3mf
description: Read Metadata/Slic3r_PE.config from 3MF archive and printed relevant print settings
resource: agentmemory://observation/obs_mv2plj0q_bd8f8823279f
tags: ["3MF file", "Slic3r Prusa Edition config", "3D printing slicer settings", "FDM printer configuration", "multi-material printing", "スタック3MF", "commandrun"]
timestamp: 2026-10-10T18:09:49.702712+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

A Python one-liner opened the 3MF archive at Stack.3mf, decoded Metadata/Slic3r_PE.config, and filtered lines for key slicer parameters. The output reveals a multi-material Prusa XL (5 extruder) print job using PETG and PLA filaments with a 0.6 mm nozzle, 0.2 mm layer height, 3 perimeters, 15% infill, and support material enabled. This documents the exact print configuration embedded in the project file.

## Facts
- Source file: /Volumes/projects/Multiboard/Stack.3mf
- Printer model: XL5IS; printer settings ID: Original Prusa XL - 5T Input Shaper 0.6 nozzle
- Nozzle diameter: 0.6 mm across all extruders
- Layer height: 0.2 mm; first layer height: 0.2 mm; max/min layer height: 0.4/0.15 mm
- Perimeters: 3; fill density: 15%; support material: enabled (1); seam position: random; variable layer height: 1
- Filament types: PETG;PLA;PLA;PETG;PLA across 5 extruders
- Filament settings IDs include Overture PETG @XL 0.6 and Breakaway PLA @XL 0.6
- Output filename format includes {input_filename_base}_0.6n_{layer_height}mm_{printing_filament_types}_XLIS_{print_time}.gcode

## Concepts
- 3MF file
- Slic3r Prusa Edition config
- 3D printing slicer settings
- FDM printer configuration
- multi-material printing
- スタック3MF

## Files
- `/Volumes/projects/Multiboard/Stack.3mf`

_Importance: 5 · Confidence: 1_
