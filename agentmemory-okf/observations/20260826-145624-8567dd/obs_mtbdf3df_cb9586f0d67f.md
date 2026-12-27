---
type: CommandRun
title: OpenSCAD compilation and STL validation of threaded standoff
description: Compiled threaded_standoff.scad to STL and verified geometry with trimesh
resource: agentmemory://observation/obs_mtbdf3df_cb9586f0d67f
tags: ["OpenSCAD", "STL mesh validation", "trimesh", "3D printing", "threaded standoff", "CAD", "commandrun"]
timestamp: 2026-08-27T10:19:25.008400+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 4
confidence: 1
---
# Summary

A Python script compiled threaded_standoff.scad using OpenSCAD to produce an STL file, then validated the mesh with trimesh. The model is watertight and manifold with 2296 faces, measuring 32.70mm tall with a 50mm flange OD and threaded section with 39.78mm major/32.00mm minor diameter.

## Facts
- OpenSCAD return code: 0, status NoError, genus -1, manifold
- STL output: /Users/davec/standoff_project/threaded_standoff_extended.stl
- Mesh: watertight=True, 2296 faces, 1152 vertices
- Height: 32.70 mm (1.287 in)
- Flange OD: 50.00 mm
- Thread major diameter: 39.780 mm, minor diameter: 32.000 mm
- Solid plug cross-section at z=3mm: diameter 48.00-50.00 mm

## Concepts
- OpenSCAD
- STL mesh validation
- trimesh
- 3D printing
- threaded standoff
- CAD

## Files
- `/Users/davec/standoff_project/threaded_standoff.scad`
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 4 · Confidence: 1_
