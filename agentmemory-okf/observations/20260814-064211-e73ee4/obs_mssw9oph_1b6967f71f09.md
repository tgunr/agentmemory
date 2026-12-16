---
type: file_write
title: Documentation of GridFinity Scoop Porting Logic
description: Technical breakdown of coordinate frame mismatch and porting strategy
resource: agentmemory://observation/obs_mssw9oph_1b6967f71f09
tags: ["OpenSCAD coordinate frames", "Geometry porting", "Bounding box analysis", "Parametric CAD", "OpenSCAD", "file_write"]
timestamp: 2026-08-14T11:59:28.082508+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 6
confidence: 1
---
# Summary

The developer documented the successful porting of the "scoop" feature into the GridFinity OpenSCAD project. It details how a coordinate frame mismatch caused the scoop to be "upside down" and invisible, and provides the specific transformation logic needed to fix it.

## Facts
- The 'extended fork' lacked scoop/tab parameters, requiring a port from 'kennetek/gridfinity-rebuilt-openscad'.
- The scoop solid's local frame is floor at Z=0, extending downward to Z=-scoop on the -Y wall.
- The target 'basic_cavity' uses a positive Z coordinate system (floor at Z=floorht, front wall at +Y).
- Correct placement requires `translate([0, 0, cavity_floor_z])` and `mirror([0, 1, 0])`.
- CLI overrides via `-D` are shadowed by in-file variable assignments (e.g., `scoop_percent = 0;`).

## Concepts
- OpenSCAD coordinate frames
- Geometry porting
- Bounding box analysis
- Parametric CAD
- OpenSCAD

## Files
- `references/gridfinity-scoop-port.md`
- `/Volumes/projects/GridFinity/gridfinity_extended_openscad/gridfinity_sliding_lid.scad`

_Importance: 6 · Confidence: 1_
