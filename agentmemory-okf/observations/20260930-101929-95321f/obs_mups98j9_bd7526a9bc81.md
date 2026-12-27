---
type: CommandRun
title: Extracted G-code tool commands and filament settings table
description: Inspected Multiboard PETG G-code file for T-index tool changes and slicer extruder mapping
resource: agentmemory://observation/obs_mups98j9_bd7526a9bc81
tags: ["G-code T-index tool commands", "slicer filament_settings_id extruder mapping", "0-based vs 1-based tool numbering", "commandrun"]
timestamp: 2026-10-01T17:03:14.802265+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

Ran grep and a Python one-liner against a G-code file to list tool change commands and parse the ; filament_settings_id slicer table. The print job uses only tool T4 (Generic PETG @XL 0.6), while extruders T1-T3 are configured for Breakaway PLA or unused PETG. This confirms which physical extruder the G-code references versus the slicer's 1-based extruder table.

## Facts
- File: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- Tool commands found at lines 2214, 2266, 2284 all use T4 S1 L0 D0
- Slicer table: Extruder 1=T0 Generic PETG @XL 0.6, Extruder 2=T1 Breakaway PLA @XL 0.6, Extruder 3=T2 Breakaway PLA @XL 0.6, Extruder 4=T3 Generic PETG @XL 0.6, Extruder 5=T4 Generic PETG @XL 0.6
- T-index is 0-based; slicer extruder numbering is 1-based

## Concepts
- G-code T-index tool commands
- slicer filament_settings_id extruder mapping
- 0-based vs 1-based tool numbering

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 3 · Confidence: 1_
