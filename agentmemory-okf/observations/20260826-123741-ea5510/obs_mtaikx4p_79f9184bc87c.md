---
type: CommandRun
title: Inspected threaded standoff STL profile
description: trimesh Z-slice diameter survey of the canonical SCAD-rendered mesh
resource: agentmemory://observation/obs_mtaikx4p_79f9184bc87c
tags: ["trimesh mesh inspection", "STL geometry profiling", "Z-slice diameter sampling", "SCAD-rendered canonical geometry", "threaded standoff component", "commandrun"]
timestamp: 2026-08-26T19:56:08.759153+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

A Python and trimesh inspection profiled the threaded standoff STL along the Z axis. The geometry shows a wide base/flange region near z=0 and z=12, a transition at z=33, and a narrower body from z=36 to z=57, with gaps indicating no vertices at sampled slices. This establishes the current canonical shape for downstream modeling and verification.

## Facts
- Loaded /Users/davec/standoff_project/threaded_standoff_extended.stl with trimesh; the mesh has 1 component.
- At z=0 diameter is 34.29; z=3 through z=9 have gaps; z=12 diameter is 34.26..34.29; z=15 through z=30 have gaps; z=33 spans 16.72..34.29.
- From z=36 through z=57, sampled diameters are 16.76..20.89 with no sampled gaps.
- The output identifies the SCAD-rendered STL as the canonical profile.

## Concepts
- trimesh mesh inspection
- STL geometry profiling
- Z-slice diameter sampling
- SCAD-rendered canonical geometry
- threaded standoff component

## Files
- `/Users/davec/standoff_project/threaded_standoff_extended.stl`

_Importance: 4 · Confidence: 1_
