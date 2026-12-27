---
type: CommandRun
title: Trimesh STL combine script fails on vertex offset broadcast error
description: python3 terminal script processing base.stl into threaded standoff
resource: agentmemory://observation/obs_mtbddj68_3e964194ca84
tags: ["trimesh", "NumPy broadcasting", "STL mesh processing", "3D mesh concatenation", "commandrun"]
timestamp: 2026-08-27T10:18:12.173855+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

A Python script used trimesh to split an STL into bottom and thread portions, combine them with a cylinder plug, apply a world X/Y offset, and export the result to /Users/davec/standoff_project/threaded_standoff_extended.stl. The export succeeded, but the local verification step failed because the 2-element offset array ax was subtracted from the (N,3) vertex array, causing a NumPy broadcasting ValueError.

## Facts
- Loaded /Volumes/projects/3D/Paint Cones/base.stl with trimesh
- Split faces at z=3.5 into bottom and thread sub-meshes
- Created cylinder plug radius=18.155, height=12.7, sections=120, shifted z by -6.35
- Shifted thread mesh up by 12.7 mm in z
- Exported combined mesh to /Users/davec/standoff_project/threaded_standoff_extended.stl
- Combined bounds: z=-12.70..31.70, height=44.40 mm
- Applied world offset ax=[908.10891724, 458.74780273] to x,y vertices
- Verification crashed: ValueError shapes (3994,3) and (2,) cannot broadcast at v2 = combined.vertices - ax
- Exit code 0 despite traceback; export completed before the error

## Concepts
- trimesh
- NumPy broadcasting
- STL mesh processing
- 3D mesh concatenation

## Files
- `/Volumes/projects/3D/Paint Cones/base.stl`
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
