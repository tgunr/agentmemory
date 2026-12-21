---
type: CommandRun
title: OpenSCAD renders threaded standoff to STL
description: Command-line 3D model compilation in standoff_project
resource: agentmemory://observation/obs_mtam6k6e_49ea729f2036
tags: ["OpenSCAD", "3D modeling", "STL export", "CGAL geometry kernel", "manifold mesh", "command-line rendering", "commandrun"]
timestamp: 2026-08-26T21:36:57.251370+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 4
confidence: 1
---
# Summary

OpenSCAD compiled threaded_standoff_with_indicator.scad into threaded_standoff_with_indicator.stl in the standoff_project directory. The render completed successfully in about 54 seconds, producing a valid manifold 3D object with 21151 vertices and 42298 facets, genus 0, and no errors. CGAL geometry caching was used during the constructive solid geometry evaluation.

## Facts
- Command: openscad -o threaded_standoff_with_indicator.stl threaded_standoff_with_indicator.scad
- Working directory: /Users/davec/standoff_project
- Total rendering time: 54.189 seconds
- Exit code: 0, no errors
- Geometry cache: 22 geometries, 987816 bytes
- CGAL cache: 5 polyhedrons, 15656750 bytes
- Mesh: 21151 vertices, 42298 facets, genus 0, manifold, status NoError

## Concepts
- OpenSCAD
- 3D modeling
- STL export
- CGAL geometry kernel
- manifold mesh
- command-line rendering

## Files
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.scad`
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.stl`

_Importance: 4 · Confidence: 1_
