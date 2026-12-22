---
type: CommandRun
title: Verified threaded standoff STL mesh dimensions
description: Python/trimesh script checked threaded_standoff_extended.stl geometry
resource: agentmemory://observation/obs_mtahhome_1138e0312ec2
tags: ["3D mesh verification", "trimesh", "STL file analysis", "threaded standoff dimensions", "commandrun"]
timestamp: 2026-08-26T19:25:38.146432+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

A trimesh-based Python verification script loaded the threaded standoff STL and printed key geometric checks: overall height, body OD, thread major/minor diameters in the z > 35 region, and the bottom solid disk zone. Results confirm the expected dimensions and that the file is a small (0.4 MB) two-component mesh.

## Facts
- Mesh file: /Users/davec/standoff_project/threaded_standoff_extended.stl
- Height: 59.18 mm (2.33 in)
- Body outer diameter: 34.29 mm
- Thread major diameter: 20.888 mm
- Thread minor diameter: 16.764 mm
- Bottom solid zone (0 < z < 32 mm): radius 8.382 .. 17.145 mm (dia 16.8 .. 34.3 mm)
- File size: 0.4 MB; 2 mesh components
- Thread zone defined as z > 35 mm

## Concepts
- 3D mesh verification
- trimesh
- STL file analysis
- threaded standoff dimensions

## Files
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 4 · Confidence: 1_
