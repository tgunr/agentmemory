---
type: CommandRun
title: Python STL measurement script failed on empty thread mask
description: Measuring standoff_bottom.stl and cono.stl with trimesh/numpy
resource: agentmemory://observation/obs_mtae6uj7_0a1d491b5bee
tags: ["STL mesh measurement", "trimesh", "numpy array masking", "coordinate centering", "commandrun"]
timestamp: 2026-08-26T17:53:13.744674+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A Python script using trimesh and numpy was run to measure dimensions of two STL files (standoff bottom and cone). It successfully printed the bottom part's centroid and total height (46.482 mm) but crashed when filtering the thread region with z > 20mm because the vertices had been centered by subtracting their mean, making the threshold invalid. This highlights a coordinate-system bug in the measurement logic.

## Facts
- Loaded /Users/davec/.hermes/attachments/standoff_bottom.stl and /Users/davec/.hermes/attachments/cono.stl
- Bottom centroid: [198.45643686, 63.85700664, 32.17539619], total height: 46.482 mm
- Script errored: ValueError zero-size array to reduction operation maximum on thread region (z > 20mm mask)
- Cause: vertices were centered by subtracting their mean, so original z > 20mm condition no longer matches centered coordinates
- Exit code reported 0 despite Python traceback

## Concepts
- STL mesh measurement
- trimesh
- numpy array masking
- coordinate centering

## Files
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`
- `/Users/davec/.hermes/attachments/cono.stl`

_Importance: 5 · Confidence: 1_
