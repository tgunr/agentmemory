---
type: CommandRun
title: Split threaded standoff STL into 3 mesh components
description: Python/trimesh inspection of /tmp/threaded_standoff.stl
resource: agentmemory://observation/obs_mtadsj40_bff99472ce30
tags: ["trimesh", "mesh splitting", "STL file", "connected components", "commandrun"]
timestamp: 2026-08-26T17:42:05.757972+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 3
confidence: 1
---
# Summary

A Python script using trimesh loaded an STL file of a threaded standoff and split it into disconnected mesh components. The mesh separates into three parts stacked along the Z axis, with components 1 and 2 overlapping in Z range (1.00..56.48 and 1.00..99.48), suggesting distinct geometric features such as threads and a shaft. This inspection informs how the standoff geometry is decomposed for further processing.

## Facts
- Loaded /tmp/threaded_standoff.stl with trimesh
- Split mesh into 3 components using m.split(only_watertight=False)
- Component 0: 216 verts, 432 faces, z range 0.00..1.00
- Component 1: 264 verts, 454 faces, z range 1.00..56.48
- Component 2: 528 verts, 982 faces, z range 1.00..99.48
- Command exited with code 0, no errors

## Concepts
- trimesh
- mesh splitting
- STL file
- connected components

## Files
- `/tmp/threaded_standoff.stl`

_Importance: 3 · Confidence: 1_
