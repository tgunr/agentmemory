---
type: CommandRun
title: Inspect gcode tool numbering and filament config
description: Multiboard 0.6mm PETG XLIS gcode uses T4 and five 0.6mm extruders
resource: agentmemory://observation/obs_mupro09y_d9086bea51f9
tags: ["gcode", "tool change", "multi-extruder", "filament mapping", "commandrun"]
timestamp: 2026-10-01T16:46:44.323260+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

The command inspected the Multiboard gcode to confirm tool numbering and extruder/filament configuration. It found T4 tool commands and five configured 0.6mm extruders with PETG and PLA filament assignments, which helps verify multi-extruder gcode mapping.

## Facts
- Grep found "T4 S1 L0 D0" at lines 2214, 2266, and 2284.
- Nozzle diameter config lists five 0.6mm nozzles.
- Filament settings IDs are Generic PETG, Breakaway PLA, Breakaway PLA, Generic PETG, and Generic PETG.
- Filament types are PETG, PLA, PLA, PETG, and PETG.

## Concepts
- gcode
- tool change
- multi-extruder
- filament mapping

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 3 · Confidence: 1_
