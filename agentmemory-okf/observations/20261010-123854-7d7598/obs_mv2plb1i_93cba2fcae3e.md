---
type: CommandRun
title: Extracted slicer config from Stack.3mf
description: Python zipfile read of Metadata/Slic3r_PE.config from 3MF archive
resource: agentmemory://observation/obs_mv2plb1i_93cba2fcae3e
tags: ["3MF file", "Slic3r PE config", "filament/extruder mapping", "メタデータ抽出", "commandrun"]
timestamp: 2026-10-10T18:09:39.363446+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

A Python script opened the 3MF archive and printed selected Slic3r PE config lines. It confirmed support material is enabled with 3 perimeters and random seam position, and revealed a 5-extruder setup alternating PETG and PLA filaments, all with 0.6 mm nozzles. This matters for understanding the print job's material and quality settings.

## Facts
- File read: /Volumes/projects/Multiboard/Stack.3mf, entry Metadata/Slic3r_PE.config
- support_material = 1, perimeters = 3, seam_position = random
- 5 extruders/filaments mapped: Overture PETG @XL 0.6, Breakaway PLA @XL 0.6, Breakaway PLA @XL 0.6, Overture PETG @XL 0.6, Generic PLA @XL 0.6
- filament_type = PETG;PLA;PLA;PETG;PLA; all nozzle_diameter = 0.6
- Command exited 0, no error

## Concepts
- 3MF file
- Slic3r PE config
- filament/extruder mapping
- メタデータ抽出

## Files
- `/Volumes/projects/Multiboard/Stack.3mf`

_Importance: 5 · Confidence: 1_
