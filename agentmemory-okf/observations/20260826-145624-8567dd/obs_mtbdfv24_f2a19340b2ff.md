---
type: CommandRun
title: STL mesh analysis of threaded standoff
description: Python/trimesh script inspected geometry of threaded_standoff_extended.stl
resource: agentmemory://observation/obs_mtbdfv24_f2a19340b2ff
tags: ["STL mesh analysis", "trimesh", "3D geometry validation", "numpy vertex inspection", "commandrun"]
timestamp: 2026-08-27T10:20:00.889547+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

A Python script using trimesh and numpy analyzed the threaded standoff STL mesh to verify its geometry. The mesh has 7 unique Z levels with total height 32.70mm. The extension region (z=0 to 12.7) contains 576 vertices between radii 18.16-25.00mm, and side wall vertices near the bore radius span the full height rather than just the extension region, which may indicate a modeling issue.

## Facts
- Mesh file: /Users/davec/standoff_project/threaded_standoff_extended.stl
- Z bounds: z_min=0.00, z_max=32.70, total height=32.70 mm
- Unique Z levels: 0, 3, 12.7, 15.7, 31.7, 31.8, 32.7 (7 levels)
- Extension region z=0 to 12.7 contains 576 vertices with radial range 18.16 to 25.00 mm
- Side wall vertices at r≈18.155 (BORE_DIA/2): 384 vertices spanning z=0.00 to 31.80, but extension should span z=0 to 12.7

## Concepts
- STL mesh analysis
- trimesh
- 3D geometry validation
- numpy vertex inspection

## Files
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
