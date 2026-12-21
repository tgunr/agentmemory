---
type: CommandRun
title: STL thread diameter analysis via trimesh
description: Compared delivered threaded_standoff_extended.stl to original standoff_bottom.stl
resource: agentmemory://observation/obs_mtaecejs_47a75735ca83
tags: ["trimesh STL mesh analysis", "thread diameter measurement", "world coordinates bounding box", "commandrun"]
timestamp: 2026-08-26T17:57:32.965780+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A Python script using trimesh analyzed the delivered threaded standoff STL in world coordinates and compared its thread geometry to the original standoff_bottom.stl. The delivered part has a 34.292 mm diameter base at z=0, a gap with no vertices from z=4 to z=28, and a threaded section from z=32 to z=56 with consistent diameters matching the original (major ~20.89 mm, minor ~16.76 mm). This confirms the delivered STL preserves the original thread geometry.

## Facts
- Delivered STL bounds: [-17.146, -17.146, 0.0] -> [17.146, 17.146, 59.18] in world coords
- Base at z=0 has diameter 34.292
- No vertices at z=4,8,12,16,20,24,28 (gap between base and thread section)
- Thread section z=32-56 has dia_min=16.753, dia_max=20.898 consistently
- Original standoff_bottom thread: major dia=20.888, minor dia=16.764
- Delivered STL thread closely matches original thread dimensions

## Concepts
- trimesh STL mesh analysis
- thread diameter measurement
- world coordinates bounding box

## Files
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`

_Importance: 5 · Confidence: 1_
