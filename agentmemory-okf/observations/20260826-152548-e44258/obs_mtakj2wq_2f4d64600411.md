---
type: CommandRun
title: STL mesh manifold and watertightness validation
description: Analyzed threaded_standoff_with_indicator.stl using trimesh
resource: agentmemory://observation/obs_mtakj2wq_2f4d64600411
tags: ["STL mesh analysis", "manifold/watertight validation", "trimesh", "non-manifold edge detection", "commandrun"]
timestamp: 2026-08-26T20:50:42.165955+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

A Python script using trimesh validated the threaded standoff STL mesh. The mesh is fully manifold with zero open edges, is watertight, spans 31.7 mm in height, has 12 bumps at 30° intervals, and the bottom plug is solid. The body surface between bumps in the z=14-22 band is continuous across all 360 degrees, confirming geometric integrity.

## Facts
- STL file: /Users/davec/standoff_project/threaded_standoff_with_indicator.stl
- Open edges (non-manifold): 0
- Open edges in band z=14-22: 0
- Watertight: True
- Height: 31.700 mm
- Bump count: 12 at 30° intervals
- Bottom plug solid: True
- Body surface verts in band (r>=19): 3591, angle spread 360.0°
- Execution duration: 10.83 seconds, exit code 0

## Concepts
- STL mesh analysis
- manifold/watertight validation
- trimesh
- non-manifold edge detection

## Files
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.stl`

_Importance: 5 · Confidence: 1_
