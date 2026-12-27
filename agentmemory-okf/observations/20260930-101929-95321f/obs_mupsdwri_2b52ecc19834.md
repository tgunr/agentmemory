---
type: CommandRun
title: Inspected G-code tool commands and filament settings
description: Parsed Multiboard G-code file for T-tool usage and slicer extruder mapping
resource: agentmemory://observation/obs_mupsdwri_2b52ecc19834
tags: ["G-code tool commands", "slicer filament settings", "T-index extruder mapping", "commandrun"]
timestamp: 2026-10-01T17:06:52.828866+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

Ran a terminal command combining grep and a Python one-liner to extract T-tool commands and filament_settings_id mappings from a Multiboard G-code file. The only tool used is T4, which maps to Extruder 5 loaded with Generic PETG @XL 0.6 in the slicer UI. This confirms the print uses a single PETG extruder despite five configured extruders.

## Facts
- File: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- Tool commands (0-based T-index) found at lines 2214, 2266, 2284, all using T4 S1 L0 D0
- Slicer UI extruder mapping: Extruder 1=T0 Generic PETG @XL 0.6; Extruder 2=T1 Breakaway PLA @XL 0.6; Extruder 3=T2 Breakaway PLA @XL 0.6; Extruder 4=T3 Generic PETG @XL 0.6; Extruder 5=T4 Generic PETG @XL 0.6
- Command exit code was 0 with no error

## Concepts
- G-code tool commands
- slicer filament settings
- T-index extruder mapping

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 4 · Confidence: 1_
