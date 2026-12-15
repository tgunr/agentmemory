---
type: CommandRun
title: Verify STL thread geometry and pitch
description: Analyzing base_centered.stl for diameter and pitch accuracy
resource: agentmemory://observation/obs_mtajfue9_ef483032bd22
tags: ["STL geometry analysis", "thread pitch", "trimesh", "numpy", "commandrun"]
timestamp: 2026-08-26T20:20:11.549544+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

The user ran a Python script using trimesh and numpy to inspect the geometric properties of an existing STL file. This was done to confirm the thread diameter and pitch before proceeding with OpenSCAD modeling.

## Facts
- Outer diameter is consistently ~39.77 mm across multiple Z-levels.
- Inner diameter is consistently ~36.32 mm across multiple Z-levels.
- Median thread pitch is 1.0625 mm.
- Mean pitch is 1.2083 mm, indicating some irregularity in sample spacing or thread geometry.

## Concepts
- STL geometry analysis
- thread pitch
- trimesh
- numpy

## Files
- `/Users/davec/standoff_project/base_centered.stl`

_Importance: 5 · Confidence: 1_
