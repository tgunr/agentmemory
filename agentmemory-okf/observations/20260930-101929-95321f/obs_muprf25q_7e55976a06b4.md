---
type: CommandRun
title: Verify T indices and filament mapping in Multiboard G-code
description: Inspected tool changes and filament settings in a 5-extruder PETG/PLA G-code file
resource: agentmemory://observation/obs_muprf25q_7e55976a06b4
tags: ["G-code tool changes", "filament settings mapping", "multi-extruder / AMS", "0-based vs 1-based indexing", "PETG and PLA filament profiles", "commandrun"]
timestamp: 2026-10-01T16:39:46.860134+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

The agent ran a shell inspection to resolve a discrepancy between G-code tool indices and slicer filament assignments for a multi-extruder print. It found only T4 tool changes and a 5-entry filament table, confirming the 0-based G-code indexing versus 1-based slicer UI indexing. This mapping matters for correctly interpreting extrusion per extruder.

## Facts
- G-code file contains three tool change lines, all T4, at lines 2214, 2266, and 2284 (e.g. "T4 S1 L0 D0" and "T4 S1 L0 D0; pick the tool").
- Confirmed T indices in the G-code are 0-based while the slicer UI is 1-based, so T4 in the file corresponds to extruder 5 in the slicer.
- The filament table has 5 entries mapped to extruders 1-5: "Generic PETG @XL 0.6", "Breakaway PLA @XL 0.6", "Breakaway PLA @XL 0.6", "Generic PETG @XL 0.6", "Generic PETG @XL 0.6".
- Command exited with code 0 and no error output.

## Concepts
- G-code tool changes
- filament settings mapping
- multi-extruder / AMS
- 0-based vs 1-based indexing
- PETG and PLA filament profiles

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 4 · Confidence: 1_
