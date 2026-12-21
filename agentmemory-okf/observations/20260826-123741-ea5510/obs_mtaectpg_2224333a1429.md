---
type: CommandRun
title: STL thread-peak analysis found no peaks
description: Python/trimesh inspection of standoff_bottom.stl thread zone
resource: agentmemory://observation/obs_mtaectpg_2224333a1429
tags: ["STL mesh analysis", "trimesh", "thread pitch detection", "numpy vertex filtering", "commandrun"]
timestamp: 2026-08-26T17:57:52.608644+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

A diagnostic Python script analyzed an STL mesh of a standoff bottom to locate thread-zone vertices and compute thread pitch via radial peaks. It filtered vertices by Z height and a +X angular wedge, yielding 676 points, but the peak-finding logic detected no valid peaks, so no pitch could be derived. The wedge/peak criteria likely need adjustment to match the actual thread geometry.

## Facts
- Loaded mesh /Users/davec/.hermes/attachments/standoff_bottom.stl with trimesh
- Rotation axis reference point: bax = [198.50015259, 63.66933632]
- Z-height mask applied: 20.5 < z < 46
- Wedge filter: |x - bax_x| > 8 and |y - bax_y| < 3, selecting +X side
- 676 wedge points matched the filter
- Radial peak detection returned empty array (peaks z: [])
- No thread-pitch candidates computed because no peaks were found
- Command exited with code 0 and no error

## Concepts
- STL mesh analysis
- trimesh
- thread pitch detection
- numpy vertex filtering

## Files
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`

_Importance: 4 · Confidence: 1_
