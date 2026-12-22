---
type: CommandRun
title: Analyzed threaded standoff STL mesh geometry
description: python3 with trimesh/numpy inspected threaded_standoff_extended.stl
resource: agentmemory://observation/obs_mtahe3ss_527eaf7b3b42
tags: ["trimesh mesh component analysis", "STL geometry verification", "threaded standoff 3D model", "commandrun"]
timestamp: 2026-08-26T19:22:51.192396+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A Python script loaded the threaded standoff STL, split it into watertight components, and verified the thread geometry starts above z=30 with correct major/minor diameters. The analysis revealed two disconnected components and a vertical gap between the bottom solid section and the threaded section, which is important for validating the 3D model design intent.

## Facts
- Mesh split into 2 components: component 0 has 480 faces spanning z=-16.4..16.3 with r_max=17.15; component 1 has 8120 faces spanning z=31.7..59.2 with r_max=17.15
- Thread region (z>30) contains 4087 vertices with radial range 8.382..17.145 mm, giving major diameter 34.290 mm and minor diameter 16.764 mm
- No vertices exist at z=2, 5, 10, 15, 20, 25, or 30, confirming a gap between the bottom section and the threaded region
- Source file: /Users/davec/standoff_project/threaded_standoff_extended.stl

## Concepts
- trimesh mesh component analysis
- STL geometry verification
- threaded standoff 3D model

## Files
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
