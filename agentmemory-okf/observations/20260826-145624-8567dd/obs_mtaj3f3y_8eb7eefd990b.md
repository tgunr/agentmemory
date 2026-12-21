---
type: CommandRun
title: Generate extended threaded standoff STL via Python/trimesh
description: Modified base.stl thread piece mounted on extended 50mm OD cylinder
resource: agentmemory://observation/obs_mtaj3f3y_8eb7eefd990b
tags: ["trimesh", "STL mesh processing", "3D geometry transformation", "numpy array manipulation", "commandrun"]
timestamp: 2026-08-26T20:10:31.864950+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

Ran a Python script using trimesh and numpy to split base.stl at z=3.0 local coordinates, extract the thread piece, recenter it, and combine it with a new 50mm OD extended base cylinder (15.7mm tall). The thread was shifted up by 12.7mm to sit atop the extended base, then exported to threaded_standoff_extended.stl with axis restored to original world XY position. Result is non-watertight with verified diameter profiles at multiple z-levels.

## Facts
- Source mesh: /Volumes/projects/3D/Paint Cones/base.stl
- Axis/world center XY: [908.10891724, 458.74780273]
- Thread piece extracted at z >= 3.0 local; 5477 faces; z range -8.0 .. 8.0
- New base: solid cylinder radius 25mm, height 15.7mm (3mm flange + 12.7mm extension)
- Output: /Users/davec/standoff_project/threaded_standoff_extended.stl
- Combined: 5957 faces, watertight=False, height 39.40mm (1.551in), OD 50.00mm
- Thread major dia 39.783mm, minor dia 31.981mm

## Concepts
- trimesh
- STL mesh processing
- 3D geometry transformation
- numpy array manipulation

## Files
- `/Volumes/projects/3D/Paint Cones/base.stl`
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
