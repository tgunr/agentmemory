---
type: CommandRun
title: STL mesh cross-section diameter analysis
description: Analyzing threaded standoff STL cross-sections at multiple Z heights
resource: agentmemory://observation/obs_mtaj7dwj_579a902a55e9
tags: ["STL mesh analysis", "trimesh", "cross-section measurement", "threaded standoff", "commandrun"]
timestamp: 2026-08-26T20:13:36.929267+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 5
confidence: 1
---
# Summary

A Python script using trimesh and NumPy analyzed a threaded standoff STL by translating vertices to a local origin and measuring radial cross-sections at multiple Z heights. The bottom solid region (z=0-12.7) produced no vertex matches at sampled heights, while the thread region (z=15.7-31.7) showed large diameters (~2070mm outer, ~2000mm inner) with periodic variation consistent with thread profile geometry.

## Facts
- STL file: /Users/davec/standoff_project/threaded_standoff_extended.stl
- Local origin offset: [908.10891724, 458.74780273, 0.0]
- Bottom solid region z=1,3,6,10,12: no vertices detected (empty output)
- Thread region z=16-30: outer dia 2069-2079mm, inner dia 1990-2001mm
- Thread diameters oscillate periodically across Z heights
- Python trimesh/NumPy script exited with code 0

## Concepts
- STL mesh analysis
- trimesh
- cross-section measurement
- threaded standoff

## Files
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 5 · Confidence: 1_
