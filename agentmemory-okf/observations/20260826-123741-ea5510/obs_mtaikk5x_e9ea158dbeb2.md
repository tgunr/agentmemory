---
type: CommandRun
title: STL comparison script failed on empty vertex filter
description: trimesh/numpy analysis of threaded standoff STL files
resource: agentmemory://observation/obs_mtaikk5x_e9ea158dbeb2
tags: ["trimesh", "STL mesh analysis", "numpy empty array reduction", "3D printing CAD", "commandrun"]
timestamp: 2026-08-26T19:55:51.954388+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

A Python script using trimesh attempted to compare two threaded standoff STL files by filtering vertices into bottom (z 1-10mm) and thread (z > 32mm) regions, then computing diameter statistics. The script crashed because at least one mesh had no vertices matching the z-coordinate filters, causing numpy min() to fail on empty arrays. The intended follow-up step—copying the SCAD render over the delivered STL—did not run.

## Facts
- Compared /tmp/threaded_standoff_from_scad.stl and /Users/davec/standoff_project/threaded_standoff_extended.stl using trimesh
- Crashed with ValueError: zero-size array to reduction operation minimum which has no identity
- Failure occurred at line 16 during np.min() on filtered vertex arrays
- Vertex filters z between 1-10mm (bottom) and z > 32mm (thread) returned empty arrays for at least one mesh
- Planned shutil.copy of SCAD render to delivered STL path did not execute due to the error
- Environment: Python 3.13.2 via pyenv, numpy, trimesh

## Concepts
- trimesh
- STL mesh analysis
- numpy empty array reduction
- 3D printing CAD

## Files
- `/tmp/threaded_standoff_from_scad.stl`
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 4 · Confidence: 1_
