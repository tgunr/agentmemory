---
type: CommandRun
title: Python trimesh boolean union failed on standoff mesh
description: Attempted to extend threaded standoff via boolean union; Blender and SCAD engines both failed
resource: agentmemory://observation/obs_mtahcz0d_31dfe57a2f92
tags: ["trimesh boolean union", "3D mesh processing", "STL file manipulation", "commandrun"]
timestamp: 2026-08-26T19:21:58.330407+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A Python script used trimesh to split a standoff STL into thread and base components, shift the thread upward by 12.7mm, and attempt a boolean union with an extended cylinder base. Both the Blender and OpenSCAD boolean engines failed, so the extended mesh was not exported and a fallback approach is required.

## Facts
- Loaded /Users/davec/.hermes/attachments/standoff_bottom.stl with trimesh
- Split mesh into thread piece (8120 faces, z 19.05..46.48) and base piece (1141 faces, z 0.0..22.0) using strict face masks
- Shifted thread up by EXT=12.7mm and created new base cylinder radius=17.145 height=32.7mm
- Boolean union with blender failed: "Not all meshes are volumes!"; SCAD engine not available
- Script exited with code 0 but export to /Users/davec/standoff_project/threaded_standoff_extended.stl did not occur; fallback needed

## Concepts
- trimesh boolean union
- 3D mesh processing
- STL file manipulation

## Files
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
