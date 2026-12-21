---
type: CommandRun
title: Inspected object_settings overrides in Multiboard 3MF files
description: Python script extracted perimeters/seam_position/extruder/slicing_mode from JSON inside two 3MF archives
resource: agentmemory://observation/obs_mv2plb6p_82d0fe492b8a
tags: ["3MF file format", "object_settings overrides", "multi-extruder 3D printing", "Bambu Studio slicer project", "commandrun"]
timestamp: 2026-10-10T18:09:39.550397+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 4
confidence: 1
---
# Summary

A Python script opened two 3MF zip archives, read the embedded project JSON, and printed object_settings overrides for objects 61-90. The results reveal per-object slicer overrides: the main Multiboard file uses extruder 0 throughout (obj 70 additionally sets 3 perimeters/random seam), while the Demo Pack file assigns extruder 5 with perimeters=3 and random seam to objects 61-69, and extruder 0 to objects 71-90. This is read-only discovery of multi-material print settings in Bambu Studio-style 3MF files.

## Facts
- Ran python3 to parse /Volumes/projects/Multiboard/Multiboard.3mf and /Volumes/projects/Multiboard/Multiboard_Demo_Pack_(FREE)/Demo Pack Parts 2 - Plate 3(restored).3mf
- 3MF JSON objects id 61-90 were inspected; most overrides are extruder only (0 or 5)
- Multiboard.3mf obj 70 has perimeters=3, seam_position=random, extruder=0; all others extruder=0
- Demo Pack objects 61-68 have perimeters=3, seam_position=random, extruder=5; obj 69 adds slicing_mode=regular; objects 71-90 have extruder=0
- Exit code 0, no errors

## Concepts
- 3MF file format
- object_settings overrides
- multi-extruder 3D printing
- Bambu Studio slicer project

## Files
- `/Volumes/projects/Multiboard/Multiboard.3mf`
- `/Volumes/projects/Multiboard/Multiboard_Demo_Pack_(FREE)/Demo Pack Parts 2 - Plate 3(restored).3mf`

_Importance: 4 · Confidence: 1_
