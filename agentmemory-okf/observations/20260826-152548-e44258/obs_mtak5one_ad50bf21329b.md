---
type: CommandRun
title: STL mesh analysis reveals indicator band defects
description: Python script with trimesh analyzed threaded_standoff_with_indicator.stl
resource: agentmemory://observation/obs_mtak5one_ad50bf21329b
tags: ["STL mesh analysis", "trimesh", "3D model validation", "indicator band", "bump detection", "commandrun"]
timestamp: 2026-08-26T20:40:17.159670+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

A Python script using trimesh analyzed a threaded standoff STL file. The mesh is watertight with correct overall dimensions and a solid bottom plug, but the indicator band analysis reveals defects: bump radii exceed expected values (max 25.009 mm vs expected ~19.35 mm), bumps appear at all 12 angles including the flat zone (0°, 30°, 330°), and flat zone vertices are present where none should exist. This indicates the 3D model's indicator feature is incorrectly generated.

## Facts
- STL file: /Users/davec/standoff_project/threaded_standoff_with_indicator.stl
- Watertight: True, Components: 1, Faces: 13278, Vertices: 6641
- Total height: 31.700 mm, Overall width: 49.999 mm
- Bottom plug at z=5: solid
- Indicator band z=14-22: Min r 19.345 mm (expected ~18.155), Max r 25.009 mm (expected ~19.35)
- Bumps found at all 12 angles including flat zone angles 0, 30, 330 (expected 10, empty flat zone)
- Flat vertices incorrectly found at angles [330, 0, 30]

## Concepts
- STL mesh analysis
- trimesh
- 3D model validation
- indicator band
- bump detection

## Files
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.stl`

_Importance: 5 · Confidence: 1_
