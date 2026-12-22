---
type: CommandRun
title: STL mesh inspection of threaded standoff with indicator
description: Python/trimesh validation of threaded_standoff_with_indicator.stl
resource: agentmemory://observation/obs_mtakdet9_e442b33e3124
tags: ["STL mesh validation", "trimesh", "3D printing geometry inspection", "watertight mesh check", "commandrun"]
timestamp: 2026-08-26T20:46:17.658941+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

A trimesh validation script inspected the threaded standoff STL. The mesh has a single component, correct height of 31.7 mm, a solid bottom plug, and all 9 indicator bumps detected at the expected angles. However, the mesh is not watertight, and radial analysis of the z=14-22 band shows unexpected vertices at r=0 and a max radius of 25.009 mm exceeding the expected ~19.35 mm bump tip radius.

## Facts
- File: /Users/davec/standoff_project/threaded_standoff_with_indicator.stl
- Watertight: False; Components: 1; Faces: 12376; Vertices: 6183
- Indicator band z=14-22: Min r 0.000 mm, Max r 25.009 mm (expected max ~19.35 mm for bump tips)
- All 9 bumps detected at expected angles: [60, 90, 120, 150, 180, 210, 240, 270, 300]
- Overall height: 31.700 mm (expected 31.7 mm)
- Bottom plug at z=5: solid

## Concepts
- STL mesh validation
- trimesh
- 3D printing geometry inspection
- watertight mesh check

## Files
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.stl`

_Importance: 5 · Confidence: 1_
