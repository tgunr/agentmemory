---
type: file_write
title: Wrote threaded_standoff.scad OpenSCAD model
description: Extended-bottom threaded standoff derived from cono.stl + standoff_bottom.stl
resource: agentmemory://observation/obs_mtadt0v0_e3f84f2b0597
tags: ["OpenSCAD", "parametric CAD", "helix thread", "threaded standoff", "3D printing", "file_write"]
timestamp: 2026-08-26T17:42:28.760796+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

Created an OpenSCAD model for a threaded standoff with the bottom extended by 10mm to keep pooled epoxy off the threads. The model defines a solid cylindrical base with a printable bottom chamfer and a real wound triangular helix thread on a minor-diameter core at the top. Measurements are derived from cono.stl and standoff_bottom.stl source STLs.

## Facts
- File written to /private/tmp/threaded_standoff.scad (2512 bytes)
- Base body diameter 34.29mm; original height 46.482mm extended by 10mm (~0.39") to 56.482mm total
- Thread: outer diameter 17.1mm, root 16.2mm, length 21.0mm, pitch 1.0mm single-start triangular helix
- Base is solid cylinder with bottom chamfer (d1=BASE_D-2 to d2=BASE_D, 1mm tall) for printability
- Threaded top section placed at z = BASE_H - THREAD_H, combining thread_core and helix_thread modules
- $fn = 96; echo outputs BASE_H, EXT, THREAD_MAJ

## Concepts
- OpenSCAD
- parametric CAD
- helix thread
- threaded standoff
- 3D printing

## Files
- `/private/tmp/threaded_standoff.scad`

_Importance: 5 · Confidence: 1_
