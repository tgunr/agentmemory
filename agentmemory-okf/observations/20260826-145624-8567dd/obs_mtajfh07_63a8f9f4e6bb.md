---
type: CommandRun
title: Analyze STL thread geometry
description: Python script to calculate thread pitch and diameter from base.stl
resource: agentmemory://observation/obs_mtajfh07_63a8f9f4e6bb
tags: ["3D mesh analysis", "thread pitch calculation", "radial profile analysis", "STL geometry extraction", "commandrun"]
timestamp: 2026-08-26T20:19:54.196785+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

A Python script used trimesh and scipy to analyze the thread geometry of a 3D model. It successfully identified the thread pitch (1.0mm) and the radial dimensions of the thread zone.

## Facts
- Median thread pitch calculated as 1.0000 mm
- Thread profile at z=10 shows outer diameter of ~39.782 mm and inner diameter of ~36.311 mm
- Detected 12 peaks in the radial profile at the specified axis [908.1089, 458.7478]

## Concepts
- 3D mesh analysis
- thread pitch calculation
- radial profile analysis
- STL geometry extraction

## Files
- `/Volumes/projects/3D/Paint Cones/base.stl`

_Importance: 5 · Confidence: 1_
