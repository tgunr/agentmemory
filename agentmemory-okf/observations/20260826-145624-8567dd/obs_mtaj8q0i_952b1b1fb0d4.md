---
type: CommandRun
title: STL mesh solidity and thread diameter inspection
description: Python/trimesh analysis of threaded_standoff_extended.stl vertex radii by Z height
resource: agentmemory://observation/obs_mtaj8q0i_952b1b1fb0d4
tags: ["trimesh STL mesh analysis", "vertex percentile diameter measurement", "threaded standoff geometry verification", "commandrun"]
timestamp: 2026-08-26T20:14:39.277579+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

Ran a trimesh-based diagnostic to verify bottom extension solidity and measure thread crest/root diameters across Z slices. The bottom extension (z=1 to 12) shows no vertices, which is unexpected and suggests either a coordinate mismatch or missing geometry in that region. The thread region from z=16 onward shows consistent dimensions: a larger transition diameter at z=16 (~50 mm outer), then stable ~39.77 mm outer / ~36.32 mm inner from z=18 to z=30.

## Facts
- Loaded mesh at /Users/davec/standoff_project/threaded_standoff_extended.stl
- Bottom extension check at z=1,3,6,10,12 returned NO VERTS at all levels (unexpected)
- Thread region z=16: outer dia 49.998 mm, inner dia 36.312 mm, n=954 vertices
- Thread region z=18-30: outer dia ~39.76-39.78 mm, inner dia ~36.31-36.33 mm, n=128 vertices each
- Exit code 0, no errors

## Concepts
- trimesh STL mesh analysis
- vertex percentile diameter measurement
- threaded standoff geometry verification

## Files
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
