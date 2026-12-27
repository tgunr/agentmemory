---
type: CommandRun
title: Analyzed G-code tool changes and filament mapping
description: Inspected Multiboard G-code for T-tool commands and slicer extruder table
resource: agentmemory://observation/obs_mupsjakq_61bb7cee3495
tags: ["G-code toolchange commands", "slicer filament settings mapping", "T-index vs extruder numbering", "commandrun"]
timestamp: 2026-10-01T17:11:04.005586+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Ran grep and a Python one-liner against a G-code file to list toolchange commands and parse the slicer's filament_settings_id table. The file only issues T4 toolchanges, which corresponds to Extruder 5 loaded with Generic PETG @XL 0.6, confirming this is a PETG-only print using the fifth extruder.

## Facts
- File: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- G-code contains T4 toolchange commands at lines 2214, 2266, 2284
- Slicer table: Extruder 1=T0 Generic PETG, Extruder 2=T1 Breakaway PLA, Extruder 3=T2 Breakaway PLA, Extruder 4=T3 Generic PETG, Extruder 5=T4 Generic PETG
- T4 maps to Extruder 5 (Generic PETG @XL 0.6) — print uses only PETG via 5th extruder
- Exit code 0, no errors

## Concepts
- G-code toolchange commands
- slicer filament settings mapping
- T-index vs extruder numbering

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 5 · Confidence: 1_
