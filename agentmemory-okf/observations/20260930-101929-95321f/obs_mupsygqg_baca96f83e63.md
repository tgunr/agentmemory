---
type: CommandRun
title: G-code tool index vs slicer extruder mapping analyzed
description: Examined Multiboard PETG G-code file for T-commands and filament settings
resource: agentmemory://observation/obs_mupsygqg_baca96f83e63
tags: ["G-code T-index tool commands", "slicer filament settings table", "0-based vs 1-based extruder indexing", "commandrun"]
timestamp: 2026-10-01T17:22:51.828665+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Ran a command to inspect tool commands and slicer filament settings in a Multiboard G-code file. The firmware uses 0-based T-indices while the UI shows 1-based extruder numbers. T4 commands in the G-code correspond to Extruder 5 in the slicer UI, both loaded with Generic PETG @XL 0.6. This mapping is critical for understanding which physical extruder is active during print operations.

## Facts
- File: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- T4 tool commands appear at G-code lines 2214, 2266, and 2284
- Slicer filament table maps Extruder 5 (1-based UI) = T4 (0-based firmware) = Generic PETG @XL 0.6
- Extruders 1-4 map to T0-T3: Generic PETG, Breakaway PLA, Breakaway PLA, Generic PETG (@XL 0.6)

## Concepts
- G-code T-index tool commands
- slicer filament settings table
- 0-based vs 1-based extruder indexing

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 5 · Confidence: 1_
