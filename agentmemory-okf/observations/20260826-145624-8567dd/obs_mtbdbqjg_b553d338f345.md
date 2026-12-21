---
type: Error
title: trimesh remove_degenerate_faces AttributeError in mesh extension script
description: Python script splitting base.stl into plug+bottom+thread and exporting extended STL
resource: agentmemory://observation/obs_mtbdbqjg_b553d338f345
tags: ["trimesh", "3D mesh processing", "STL export", "Python API attribute error", "error"]
timestamp: 2026-08-27T10:16:48.408793+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

A Python/trimesh script intended to extend a threaded standoff by inserting a solid plug and shifting the thread upward failed with an AttributeError because trimesh.Trimesh has no remove_degenerate_faces method (the API suggests nondegenerate_faces). The exception halted execution before combined.export() could write the output STL, so no extended file was produced.

## Facts
- Command: python3 script using trimesh to process /Volumes/projects/3D/Paint Cones/base.stl
- Error: AttributeError: 'Trimesh' object has no attribute 'remove_degenerate_faces'; suggestion: 'nondegenerate_faces'
- Failure occurred at line 32 (combined.remove_degenerate_faces()) before export to /Users/davec/standoff_project/threaded_standoff_extended.stl
- Script splits mesh at z=4.0 into bottom (z<4) and thread (z>=4), adds 12.7 mm plug cylinder (radius 18.155, 120 sections), shifts thread up by EXT
- World XY offset applied: [908.10891724, 458.74780273]; combined.export() never reached due to exception
- Exit code was 0 despite the Python traceback being printed to stderr

## Concepts
- trimesh
- 3D mesh processing
- STL export
- Python API attribute error

## Files
- `/Volumes/projects/3D/Paint Cones/base.stl`
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
