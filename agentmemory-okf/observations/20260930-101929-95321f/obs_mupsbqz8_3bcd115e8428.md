---
type: CommandRun
title: G-code T-tool and filament extruder mapping analyzed
description: Inspected Multiboard G-code for T-index usage and slicer extruder assignments
resource: agentmemory://observation/obs_mupsbqz8_3bcd115e8428
tags: ["G-code tool indexing", "3D printing slicer extruder mapping", "filament_settings_id parsing", "PETG printing", "commandrun"]
timestamp: 2026-10-01T17:05:12.015188+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

Analyzed a Multiboard G-code file to correlate T-tool commands with slicer extruder assignments. Found T4 used three times in the G-code, corresponding to Extruder 5 (Generic PETG @XL 0.6) in the slicer's 1-based indexing. All five extruders were parsed from filament_settings_id comments to establish the T-index to material mapping.

## Facts
- File: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- T4 commands found at G-code lines 2214, 2266, 2284
- Slicer maps 5 extruders (1-based) to T-indices T0-T4 (0-based)
- Extruder 1 = T0: Generic PETG @XL 0.6
- Extruder 2 = T1: Breakaway PLA @XL 0.6
- Extruder 3 = T2: Breakaway PLA @XL 0.6
- Extruder 4 = T3: Generic PETG @XL 0.6
- Extruder 5 = T4: Generic PETG @XL 0.6

## Concepts
- G-code tool indexing
- 3D printing slicer extruder mapping
- filament_settings_id parsing
- PETG printing

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 4 · Confidence: 1_
