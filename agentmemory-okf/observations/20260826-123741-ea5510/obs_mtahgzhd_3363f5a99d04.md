---
type: CommandRun
title: Analyzed radial profile of threaded standoff STL
description: Python script measured radius vs height from z=0 to z=57
resource: agentmemory://observation/obs_mtahgzhd_3363f5a99d04
tags: ["STL mesh analysis", "radial profile vs height", "trimesh vertex sampling", "commandrun"]
timestamp: 2026-08-26T19:25:05.566567+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

Ran a Python script using trimesh to compute the radial profile of the final threaded standoff STL. The analysis confirmed the base extends to radius 17.145mm at z=0, there is a gap with no vertices from z=3 to z=30, and the threaded section from z=36 to z=57 has a consistent diameter between 16.764mm and 20.888mm.

## Facts
- STL file: /Users/davec/standoff_project/threaded_standoff_extended.stl
- Used trimesh and numpy to sample vertices at z intervals of 3mm
- Base at z=0: r_max=17.145mm, diameter max=34.290mm
- No vertices between z=3 and z=30
- Threaded section z=36 to z=57: r_min=8.382mm, r_max=10.444mm
- Thread diameter range: 16.764mm to 20.888mm

## Concepts
- STL mesh analysis
- radial profile vs height
- trimesh vertex sampling

## Files
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
