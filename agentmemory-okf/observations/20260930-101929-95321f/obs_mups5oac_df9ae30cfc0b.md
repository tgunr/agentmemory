---
type: CommandRun
title: Confirmed T-index vs slicer extruder numbering mismatch
description: G-code uses only T4 while slicer table lists five filaments
resource: agentmemory://observation/obs_mups5oac_df9ae30cfc0b
tags: ["G-code tool commands", "extruder indexing", "slicer filament settings", "commandrun"]
timestamp: 2026-10-01T17:00:28.593814+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The command inspected tool-selection commands and the slicer filament table in the target g-code. It found that every tool command selects T4, which maps to the fifth slicer extruder under zero-based indexing, while the slicer table defines five extruders. This confirms an offset between g-code T indices and one-based slicer extruder numbering.

## Facts
- File: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- G-code tool commands occur at lines 2214, 2266, and 2284 as `T4 S1 L0 D0`
- Line 2266 includes the comment `pick the tool`
- Slicer `filament_settings_id` table lists five filaments: Generic PETG, Breakaway PLA, Breakaway PLA, Generic PETG, Generic PETG
- G-code T indices are 0-based, so T4 corresponds to the fifth slicer extruder
- No T0 through T3 tool commands were present in the searched output

## Concepts
- G-code tool commands
- extruder indexing
- slicer filament settings

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 5 · Confidence: 1_
