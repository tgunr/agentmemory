---
type: CommandRun
title: Analyzed threaded standoff STL mesh dimensions
description: Python/trimesh inspection of threaded_standoff_extended.stl
resource: agentmemory://observation/obs_mtaj7y7n_5df4ecd2b2eb
tags: ["STL mesh analysis", "trimesh", "threaded standoff dimensions", "major/minor thread diameter", "commandrun"]
timestamp: 2026-08-26T20:14:03.250065+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

A Python script using trimesh and numpy inspected the threaded standoff STL, confirming it is origin-centered with a 50 mm XY footprint and 31.7 mm height. The thread region (z=15.7–31.7) shows consistent major diameter ~39.78 mm and minor diameter ~36.3 mm, matching the original design, though the aggregate minor calculation yielded 31.98 mm, suggesting measurement or geometry nuance worth noting.

## Facts
- Mesh file: /Users/davec/standoff_project/threaded_standoff_extended.stl
- Bounds: [-25, -25, 0] to [25, 25, 31.7]; height 31.7 mm; centered at origin in XY
- Thread region spans z=15.7 to 31.7 mm
- Thread major diameter ~39.78 mm (matches original ~39.78)
- Thread root/minor diameter ~36.31-36.33 mm across z=16-30
- Aggregate minor diameter over z>15.7 returned 31.98 mm, diverging from expected ~36.31

## Concepts
- STL mesh analysis
- trimesh
- threaded standoff dimensions
- major/minor thread diameter

## Files
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
