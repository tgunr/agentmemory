---
type: CommandRun
title: Re-centered threaded standoff STL mesh at origin
description: python3 trimesh script on /Users/davec/standoff_project/threaded_standoff_extended.stl
resource: agentmemory://observation/obs_mtahfsmm_66ff6381dbd3
tags: ["trimesh", "STL mesh processing", "3D printing preparation", "PrusaSlicer", "commandrun"]
timestamp: 2026-08-26T19:24:10.028141+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A Python script used trimesh to translate the threaded standoff STL so its XY center and minimum Z sit at the origin for PrusaSlicer, then overwrote the file. Verification output shows the re-centered bounds, a 59.18 mm height, no low-Z vertices in the plain-bottom check, thread diameters, and that the mesh comprises 2 components.

## Facts
- Loaded STL with trimesh and re-centered vertices by subtracting [198.50015259, 63.66933632, min_z]
- Re-exported to /Users/davec/standoff_project/threaded_standoff_extended.stl
- New bounds: [-17.14500427, -17.14500237, 0.0] to [17.14500427, 17.14500236, 59.18200302]
- Height: 59.18 mm
- No vertices at z = 1, 3, 5, 10, 15, 20, 25, 30 mm (plain bottom region confirmed)
- Thread region z>32: major dia 34.290 mm, minor dia 0.000 mm
- Mesh split into 2 components
- Exit code 0, no errors

## Concepts
- trimesh
- STL mesh processing
- 3D printing preparation
- PrusaSlicer

## Files
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
