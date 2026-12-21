---
type: CommandRun
title: Analyzed standoff_bottom.stl wall diameters and thread pitch
description: Python/trimesh script measured inner/outer wall diameters vs height and thread crest spacing
resource: agentmemory://observation/obs_mtaeb7y2_2a411c5e284d
tags: ["3D mesh analysis", "trimesh", "wall diameter measurement", "thread pitch analysis", "standoff geometry", "commandrun"]
timestamp: 2026-08-26T17:56:37.750601+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A Python script using trimesh and numpy analyzed the standoff_bottom.stl mesh to determine wall thicknesses at various heights and estimate thread pitch. The bottom face at z=0 has a uniform 34.290 mm diameter, while the threaded section from z=20 to z=46 mm has a constant outer diameter of 20.888 mm and inner diameter of 16.764 mm. Thread crest z-samples yielded a median gap of 0.0340 mm, providing data for thread pitch estimation.

## Facts
- Input mesh: /Users/davec/.hermes/attachments/standoff_bottom.stl
- Bbox center axis used for radial measurements: [198.50015259, 63.66933632]
- At z=0: outer and inner diameter both 34.290 mm (n=53 points)
- From z=20 to z=46 mm: outer diameter constant 20.888 mm, inner diameter constant 16.764 mm
- Thread crest analysis: 559 crest points in z range 20-46.5 mm
- Thread z-gap: median 0.0340 mm, mean 0.0474 mm

## Concepts
- 3D mesh analysis
- trimesh
- wall diameter measurement
- thread pitch analysis
- standoff geometry

## Files
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`

_Importance: 5 · Confidence: 1_
