---
type: CommandRun
title: OpenSCAD renders threaded standoff SCAD to STL successfully
description: headless openscad CLI export produced manifold 3D mesh, no errors
resource: agentmemory://observation/obs_mtalx2rf_5c142d190ae9
tags: ["OpenSCAD CLI", "STL export", "manifold mesh validation", "CGAL geometry cache", "threaded standoff 3D model", "commandrun"]
timestamp: 2026-08-26T21:29:34.776730+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 4
confidence: 1
---
# Summary

Rendered the OpenSCAD source threaded_standoff_with_indicator.scad into threaded_standoff_with_indicator.stl using the headless openscad CLI. The export completed cleanly in under a second and produced a valid manifold mesh, confirming the threaded standoff model is geometrically sound for printing.

## Facts
- Command: cd /Users/davec/standoff_project && openscad -o threaded_standoff_with_indicator.stl threaded_standoff_with_indicator.scad 2>&1
- Timeout 120s; exit_code 0, no stderr errors
- Output mesh is a manifold 3D object with Status: NoError
- Genus: 229, Vertices: 7196, Facets: 15304
- Total rendering time: 0:00:00.077
- Geometries in cache: 20 (1,014,272 bytes); CGAL Polyhedrons in cache: 5 (3,311,000 bytes)

## Concepts
- OpenSCAD CLI
- STL export
- manifold mesh validation
- CGAL geometry cache
- threaded standoff 3D model

## Files
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.scad`
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.stl`

_Importance: 4 · Confidence: 1_
