---
type: CommandRun
title: OpenSCAD to STL conversion and mesh analysis
description: threaded_standoff.scad rendered to STL and analyzed with trimesh
resource: agentmemory://observation/obs_mtaik2vs_3951b1d116ac
tags: ["OpenSCAD STL conversion", "trimesh mesh analysis", "threaded standoff CAD", "commandrun"]
timestamp: 2026-08-26T19:55:29.558069+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

Converted an OpenSCAD threaded standoff model to STL and analyzed the mesh with trimesh. The render succeeded with 4563 vertices and 9122 facets, height 59.18 mm, and thread dimensions major 20.888 mm / minor 16.764 mm. The bottom-solid verification failed because no vertices existed in the expected z range (0–11), causing a numpy ValueError; the pipeline exit code was misleadingly 0 because it reflected head, not the Python script.

## Facts
- OpenSCAD source: /Users/davec/standoff_project/threaded_standoff.scad
- Output STL: /tmp/threaded_standoff_from_scad.stl
- EXT = 12.7 mm, total height = 59.182 mm
- Mesh: 4563 vertices, 9122 facets
- Height: 59.18 mm
- Thread region (z > 32): major diameter 20.888 mm, minor diameter 16.764 mm
- Bottom solid check (0 < z < 11) returned zero-size array; Python script crashed with ValueError
- Exit code 0 is misleading — it came from the head command, not the failing Python script

## Concepts
- OpenSCAD STL conversion
- trimesh mesh analysis
- threaded standoff CAD

## Files
- `/Users/davec/standoff_project/threaded_standoff.scad`
- `/tmp/threaded_standoff_from_scad.stl`

_Importance: 4 · Confidence: 1_
