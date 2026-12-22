---
type: CommandRun
title: STL thread coordinate and diameter verification
description: Python/trimesh inspection of threaded standoff STL geometry
resource: agentmemory://observation/obs_mtaj5qmj_80dd5fc61bc1
tags: ["trimesh STL mesh inspection", "coordinate transformation", "local coordinate verification", "thread geometry diameter measurement", "unit scaling mismatch", "commandrun"]
timestamp: 2026-08-26T20:12:20.105365+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 6
confidence: 1
---
# Summary

A Python/trimesh inspection loaded the threaded standoff STL, shifted vertices by a world-axis offset, and checked height plus thread-region diameters. The mesh height and thread z-range looked plausible, but the computed thread major/minor diameters are far larger than the stated original values (~39.78/~36.31 mm), suggesting a unit/coordinate-scaling or vertex-data issue despite exit code 0.

## Facts
- Loaded /Users/davec/standoff_project/threaded_standoff_extended.stl with trimesh and subtracted world axis [908.10891724, 458.74780273, 0.0] from vertices to obtain local coordinates.
- Reported total mesh height 31.70 mm (1.248 in).
- Thread region was defined as local z > 15.7 mm; observed thread z range was 15.73 .. 31.70 mm.
- Computed thread major diameter 2074.581 mm (orig ~39.78) and minor diameter 1995.053 mm (orig ~36.31).
- Command exited 0 with no stderr error; no bottom-solid z-slice lines were printed for z=1,3,6,10,12.

## Concepts
- trimesh STL mesh inspection
- coordinate transformation
- local coordinate verification
- thread geometry diameter measurement
- unit scaling mismatch

## Files
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 6 · Confidence: 1_
