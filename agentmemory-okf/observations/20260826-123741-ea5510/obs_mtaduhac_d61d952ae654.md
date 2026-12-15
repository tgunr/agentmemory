---
type: CommandRun
title: Analyze STL mesh thread geometry
description: Python script to calculate thread diameter and pitch from standoff STL
resource: agentmemory://observation/obs_mtaduhac_d61d952ae654
tags: ["mesh analysis", "thread pitch calculation", "STL geometry", "trimesh", "commandrun"]
timestamp: 2026-08-26T17:43:36.706665+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

Used a Python script with trimesh and numpy to perform geometric analysis on a standoff STL file. The analysis extracted the radial profile and calculated the thread pitch by identifying peaks in the Z-axis crest distribution.

## Facts
- Thread region radial bounds: min 8.381, max 10.445
- Major diameter: ~20.89, Minor diameter: ~16.76
- Median thread pitch: 1.13
- Analyzed Z-range [24, 46.5] for crest peaks

## Concepts
- mesh analysis
- thread pitch calculation
- STL geometry
- trimesh

## Files
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`

_Importance: 5 · Confidence: 1_
