---
type: CommandRun
title: Re-render threaded standoff SCAD with higher resolution and verify mesh
description: Bumped $fn 72→96 and slices 160→180, exported STL, checked watertightness/dimensions with trimesh
resource: agentmemory://observation/obs_mtadxnkz_442676c41283
tags: ["OpenSCAD parametric modeling", "STL mesh export", "trimesh watertight verification", "tessellation resolution $fn", "threaded standoff geometry", "3D print part validation", "commandrun"]
timestamp: 2026-08-26T17:46:04.833059+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

Regenerated the threaded standoff model at higher tessellation ($fn 96, 180 slices) and re-exported the STL. Verification confirms a single watertight, genus-179 solid (107,226 facets) with 56.48 mm total height and 34.29 mm body diameter, matching the SCAD's ECHO total.

## Facts
- Patched /tmp/threaded_standoff.scad via python heredoc: replaced '$fn = 72;' with '$fn = 96;' and 'slices = 160' with 'slices = 180', writing /tmp/threaded_standoff_scad2.scad
- openscad exported /tmp/threaded_standoff.stl; filtered log noise with grep -vE "Geometries|CGAL|cache|rendering|Top level"
- ECHO: "BASE_H", 30, "EXT", 10, "total", 56.48
- OpenSCAD status: NoError; Genus 179; Vertices 53257; Facets 107226
- trimesh: Watertight = True, faces 107226, verts 53257, Components = 1
- Height 56.48 mm = 2.224 in; body diameter 34.29 mm
- Exit code 0, timeout 400s

## Concepts
- OpenSCAD parametric modeling
- STL mesh export
- trimesh watertight verification
- tessellation resolution $fn
- threaded standoff geometry
- 3D print part validation

## Files
- `/tmp/threaded_standoff.scad`
- `/tmp/threaded_standoff_scad2.scad`
- `/tmp/threaded_standoff.stl`

_Importance: 5 · Confidence: 1_
