---
type: file_write
title: Create OpenSCAD Threaded Standoff Model
description: Generating a parameterized 3D model with an extended base
resource: agentmemory://observation/obs_mtadvj8v_483ed9bd59d2
tags: ["OpenSCAD", "Parametric modeling", "Helical threads", "3D printing design", "file_write"]
timestamp: 2026-08-26T17:44:25.901376+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

The user created a new OpenSCAD file defining a threaded standoff. The design includes an extended bottom section to facilitate epoxy pooling below the threads, matching specific dimensions from an existing STL profile.

## Facts
- Model is based on standoff_bottom.stl profile
- Body radius: 17.146mm
- Thread parameters: major radius 10.445mm, minor radius 8.381mm, pitch 1.13mm
- Added a 10mm extension (EXT) to allow epoxy to sit below threads
- Uses helix_thread module with linear_extrude and twist

## Concepts
- OpenSCAD
- Parametric modeling
- Helical threads
- 3D printing design

## Files
- `/tmp/threaded_standoff.scad`

_Importance: 5 · Confidence: 1_
