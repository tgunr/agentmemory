---
type: CommandRun
title: Analyzed STL mesh for helical thread geometry using Python/trimesh
description: base.stl cylindrical thread pitch and bore analysis
resource: agentmemory://observation/obs_mtaj2jmm_9b56f7ddea9b
tags: ["3D mesh analysis", "trimesh", "STL file", "helical thread detection", "cylindrical coordinate analysis", "thread pitch measurement", "commandrun"]
timestamp: 2026-08-26T20:09:51.067768+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

A Python script using trimesh and numpy analyzed base.stl to determine whether the outer surface and inner bore have helical threads. The outer surface shows two distinct radius bands consistent with external threading, while the inner bore measures as a smooth cylinder with a possible internal thread pitch signature around 1.5 mm median (alternating 2.4062/0.5938 mm). Results inform the thread geometry of the 3D-printed part.

## Facts
- Mesh loaded: /Volumes/projects/3D/Paint Cones/base.stl; rotation axis reference point [908.10891724, 458.74780273]
- Outer surface (z 3-19, r > 18): 2044 points, radius range 18.156-19.892 mm with two bands (~18.2 mm and ~19.85 mm), ~1022 points each, indicating external helical threads
- Outer crest peaks at angle 0: 75 found; median pitch 0.0625 mm with candidates dominated by small values (~0.03-0.94 mm), likely mesh/artifact noise
- Inner bore (z 3-19, r < 19): 1022 points, smooth radius range 18.156-18.174 mm
- Inner bore crest peaks at angle 0: 9 found; alternating pitch diffs 2.4062/0.5938 mm, median pitch 1.5000 mm
- Top face (z~19): radius range 15.991-19.891 mm

## Concepts
- 3D mesh analysis
- trimesh
- STL file
- helical thread detection
- cylindrical coordinate analysis
- thread pitch measurement

## Files
- `/Volumes/projects/3D/Paint Cones/base.stl`

_Importance: 5 · Confidence: 1_
