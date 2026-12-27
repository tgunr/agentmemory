---
type: file_write
title: Threaded standoff SCAD with extended bottom
description: OpenSCAD design extending base height by 10mm for epoxy pooling
resource: agentmemory://observation/obs_mtadtf8q_0a5d801b75b1
tags: ["OpenSCAD", "threaded standoff", "helix thread", "linear_extrude twist", "file_write"]
timestamp: 2026-08-26T17:42:47.400814+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

An OpenSCAD model of a threaded standoff was created with the base height extended by 10mm so pooled epoxy remains below the threads. Geometry uses a base cylinder with bottom chamfer and a helical thread barrel built via twisted linear extrusion.

## Facts
- File written to /tmp/threaded_standoff.scad (2395 bytes)
- Base diameter BASE_D = 34.29, original height BASE_H_ORIG = 46.482, extended EXT = 10.0, total BASE_H = 56.482
- Thread parameters: major 17.1, minor 16.2, height 21.0, pitch 1.0
- Bottom extension keeps pooled epoxy below threads
- Thread created via linear_extrude with twist (360*turns), triangular tooth profile
- Standoff includes base cylinder, 1mm chamfer at bottom, threaded barrel at top

## Concepts
- OpenSCAD
- threaded standoff
- helix thread
- linear_extrude twist

## Files
- `/tmp/threaded_standoff.scad`

_Importance: 5 · Confidence: 1_
