---
type: CommandRun
title: Measured STL mesh dimensions of standoff and cone parts
description: Python/trimesh script analyzing two attachment STL files
resource: agentmemory://observation/obs_mtae75ny_c14e794ad9cc
tags: ["3D mesh measurement", "trimesh STL analysis", "thread pitch measurement", "commandrun"]
timestamp: 2026-08-26T17:53:28.171691+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

A Python script using trimesh and numpy was executed to measure geometric properties of two STL meshes: a standoff bottom part and a cone part. The script computed heights, Z ranges, thread region diameters and pitch, bottom outer diameter, and cone top/bottom radii in original mesh coordinates, providing dimensional data for mechanical fit analysis.

## Facts
- Ran python3 script using trimesh to load /Users/davec/.hermes/attachments/standoff_bottom.stl and cono.stl
- Standoff bottom total height: 46.482 mm, Z range 0.000 to 46.482 mm
- Thread region (z>20mm): major diameter 437.811 mm, minor diameter 396.034 mm, height 26.477 mm, median pitch 0.025 mm
- Bottom region (z<20mm): outer radius 225.585 mm, outer diameter 451.170 mm
- Cone Z range: 0.000 to 42.000 mm
- Cone bottom (z<5mm): outer diameter 1517.635 mm, inner diameter 1421.658 mm
- Cone top (z>35mm): max radius 741.604 mm

## Concepts
- 3D mesh measurement
- trimesh STL analysis
- thread pitch measurement

## Files
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`
- `/Users/davec/.hermes/attachments/cono.stl`

_Importance: 4 · Confidence: 1_
