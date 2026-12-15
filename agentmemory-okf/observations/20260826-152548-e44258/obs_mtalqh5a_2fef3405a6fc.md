---
type: CommandRun
title: STL Geometry Analysis
description: Verifying dimensions and indicator band features of standoff STL
resource: agentmemory://observation/obs_mtalqh5a_2fef3405a6fc
tags: ["STL geometry validation", "mesh watertightness", "trimesh analysis", "radius checking", "commandrun"]
timestamp: 2026-08-26T21:24:26.828176+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

The user ran a Python script using trimesh to validate the geometry of 'threaded_standoff_with_indicator.stl'. While the bump count and basic dimensions are correct, the analysis revealed unexpected vertices near the bore, suggesting potential geometry errors or artifacts in that region.

## Facts
- Mesh is watertight but contains 13 components.
- Dimensions: Height 31.700 mm, Width 55.784 mm.
- Indicator band radii: Min 15.991 mm, Max 27.953 mm.
- Detected 12 bumps as expected.
- Issue identified: 83 vertices near the bore (r < 18), where 0 are expected.
- Bottom plug is solid at z=5.

## Concepts
- STL geometry validation
- mesh watertightness
- trimesh analysis
- radius checking

## Files
- `/Users/davec/standoff_project/threaded_standoff_with_indicator.stl`

_Importance: 5 · Confidence: 1_
