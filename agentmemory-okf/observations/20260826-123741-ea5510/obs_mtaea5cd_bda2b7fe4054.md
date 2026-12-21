---
type: CommandRun
title: STL mesh diameter profile analysis via trimesh
description: Profiled threaded_standoff_extended.stl at 3mm Z intervals
resource: agentmemory://observation/obs_mtaea5cd_bda2b7fe4054
tags: ["trimesh", "STL mesh analysis", "diameter profile", "3D printing", "threaded standoff", "commandrun"]
timestamp: 2026-08-26T17:55:47.721344+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A trimesh-based Python script profiled the delivered threaded standoff STL by slicing at 3mm Z intervals and reporting min/max diameters. The mesh shows a consistent body diameter (~16.75mm min, ~20.90mm max) from z=6 to z=30, with a wider 34.29mm flare at z=3, and no geometry above z=33mm. This validates the physical dimensions of the printed part against design intent.

## Facts
- Python script loaded /Users/davec/standoff_project/threaded_standoff_extended.stl using trimesh
- Vertices were centered at bounds mean; min/max radial diameters computed at z = 0, 3, 6, ..., 57
- No vertices exist at z=0.0 or z>=33.0 (levels 33-57 all report no verts)
- At z=3.0: dia_min=16.753, dia_max=34.292 (wider flare section)
- At z=6.0 through z=30.0: dia_min=16.753, dia_max=20.898 consistently
- Exit code 0, no errors

## Concepts
- trimesh
- STL mesh analysis
- diameter profile
- 3D printing
- threaded standoff

## Files
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
