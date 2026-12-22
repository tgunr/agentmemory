---
type: CommandRun
title: STL mesh analysis of threaded standoff with indicator
description: Python/trimesh script validated geometry of threaded_standoff_with_indicator.stl
resource: agentmemory://observation/obs_mtakihs4_82b0a3229b18
tags: ["STL mesh analysis", "trimesh", "3D geometry validation", "indicator band bump detection", "commandrun"]
timestamp: 2026-08-26T20:50:14.785024+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

A Python script using trimesh analyzed the STL mesh of a threaded standoff with an indicator band. The mesh is watertight with a single component, confirming manifold geometry. The bottom plug at z=5 is solid. Analysis of the indicator band (z=14-22) found 12 bumps at 30° intervals and continuous smooth body surface between them, though measured radii (min 15.991, max 25.009) deviate from expected body surface (~19.892) and bump tips (~21.09), indicating bumps are more pronounced than anticipated.

## Facts
- File: /Users/davec/standoff_project/threaded_standoff_with_indicator.stl
- Watertight: True, Components: 1, Genus: -8
- Faces: 12838, Vertices: 6411
- Height: 31.700 mm, Width: 49.999 mm
- Bottom plug at z=5: solid ✓
- Indicator band z=14-22: Min r 15.991 mm, Max r 25.009 mm
- 12 bumps detected at angles [0, 30, 60, 90, 120, 150, 180, 210, 240, 270, 300, 330]
- 1259 smooth body surface vertices between bumps, angles span 0.3° to 358.6°

## Concepts
- STL mesh analysis
- trimesh
- 3D geometry validation
- indicator band bump detection

## Files
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.stl`

_Importance: 5 · Confidence: 1_
