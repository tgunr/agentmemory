---
type: file_write
title: Threaded standoff OpenSCAD model with extended bottom
description: /tmp/threaded_standoff.scad written (1171 bytes)
resource: agentmemory://observation/obs_mtadttjl_613c6ecab142
tags: ["OpenSCAD", "3D printing", "threaded standoff", "helix thread", "linear_extrude twist", "file_write"]
timestamp: 2026-08-26T17:43:05.934022+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

Created a new OpenSCAD file defining a threaded standoff whose base height is extended by 10mm (56.482 total) so pooled epoxy remains below the threads. The model uses a real helix thread via linear_extrude twist and includes a bottom chamfer.

## Facts
- OpenSCAD model of a threaded standoff with bottom extended 10mm so pooled epoxy stays below threads
- BASE_D = 34.29, BASE_H = BASE_H_ORIG (46.482) + EXT (10.0) = 56.482
- Thread: major 17.1, minor 16.2, height 21.0, pitch 1.0; helix_thread uses linear_extrude with 360*turns twist
- standoff module: base cylinder, bottom chamfer (d1 BASE_D-2 to d2 BASE_D), threaded top at z = BASE_H - THREAD_H
- $fn = 120 for smooth rendering

## Concepts
- OpenSCAD
- 3D printing
- threaded standoff
- helix thread
- linear_extrude twist

## Files
- `/tmp/threaded_standoff.scad`

_Importance: 5 · Confidence: 1_
