---
type: CommandRun
title: Analyze STL thread pitch
description: Python script to extract geometric thread characteristics from base.stl
resource: agentmemory://observation/obs_mtajf3k1_075e3e4ba091
tags: ["STL mesh analysis", "thread pitch calculation", "geometric feature extraction", "single-start thread", "commandrun"]
timestamp: 2026-08-26T20:19:36.766784+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

Ran a Python script using trimesh and numpy to analyze the geometry of a 3D model. The script calculated the thread pitch by examining vertex distributions at the crests and roots, as well as performing an angular sweep to confirm the thread type.

## Facts
- Median thread pitch identified as 0.0310 mm
- Outer crest count: 175
- Inner root count: 127
- Angular sweep at z=10 and z=15 confirms a single-start thread (1 peak per circle)
- Thread region defined as z > 4

## Concepts
- STL mesh analysis
- thread pitch calculation
- geometric feature extraction
- single-start thread

## Files
- `/Volumes/projects/3D/Paint Cones/base.stl`

_Importance: 5 · Confidence: 1_
