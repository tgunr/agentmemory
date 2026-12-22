---
type: file_write
title: Write OpenSCAD threaded standoff model with extended bottom
description: /Users/davec/standoff_project/threaded_standoff.scad
resource: agentmemory://observation/obs_mtaii6w5_fb9e030707cb
tags: ["OpenSCAD", "3D modeling", "threaded standoff", "STL import", "epoxy pooling", "file_write"]
timestamp: 2026-08-26T19:54:01.442500+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

Wrote an OpenSCAD model for a threaded standoff with an extended bottom section. The design reuses exact thread geometry from standoff_bottom.stl via an imported STL, adding a 12.7mm extension below the threads so pooled epoxy stays clear of the threaded region. A tiny bottom chamfer improves printability.

## Facts
- Wrote threaded_standoff.scad (1262 bytes), verified true, dirs created
- Thread geometry copied exactly from standoff_bottom.stl: major 20.89mm, minor 16.76mm
- Bottom extended by EXT = 12.7mm (1/2 inch) so pooled epoxy stays below threads
- Body radius 17.145mm (34.29mm OD), body height 19.3mm, thread height 26.48mm
- Imports original_thread.stl for thread profile via original_thread() module
- Total height echo: 19.3 + 12.7 + 26.48 = 58.48mm
- Lint skipped: no linter for .scad files

## Concepts
- OpenSCAD
- 3D modeling
- threaded standoff
- STL import
- epoxy pooling

## Files
- `/Users/davec/standoff_project/threaded_standoff.scad`

_Importance: 5 · Confidence: 1_
