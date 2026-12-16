---
type: file_write
title: Create OpenSCAD Threaded Standoff Model
description: Generated parametric SCAD file for a threaded standoff with an extended base
resource: agentmemory://observation/obs_mtadwe60_057f2bb8625e
tags: ["OpenSCAD", "Parametric modeling", "Helical threads", "3D printing geometry", "file_write"]
timestamp: 2026-08-26T17:45:05.974163+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A parametric OpenSCAD script was created to model a threaded standoff. The design allows for a bottom extension to enable epoxy pooling below the threads, while maintaining the original body radius and thread dimensions.

## Facts
- Model uses BODY_R = 17.146 and THREAD_H = 26.48
- Thread parameters: MAJ_R = 10.445, MIN_R = 8.381, PITCH = 1.13
- Includes an EXT parameter (default 10.0) to extend the bottom for epoxy pooling
- Implements helical threads using linear_extrude with twist and a polygon tooth profile

## Concepts
- OpenSCAD
- Parametric modeling
- Helical threads
- 3D printing geometry

## Files
- `/tmp/threaded_standoff.scad`

_Importance: 5 · Confidence: 1_
