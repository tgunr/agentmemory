---
type: CommandRun
title: Trimesh analysis of threaded_standoff.stl
description: Mesh inspection script with trailing NameError for undefined EXT variable
resource: agentmemory://observation/obs_mtadu2k9_23e23a04cc55
tags: ["trimesh mesh inspection", "STL geometry validation", "commandrun"]
timestamp: 2026-08-26T17:43:17.623170+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 3
confidence: 1
---
# Summary

Inspected the threaded standoff STL mesh using trimesh, confirming it is watertight, single-component, ~34.29mm square base by ~56.49mm tall (2.224 in). The script aborted on the last line because the variable EXT was never defined, so the extended-bottom height was not printed.

## Facts
- File: /tmp/threaded_standoff.stl
- Vertices: 486, Faces: 968
- Bounds (mm): [-17.145, -17.145, -0.01] to [17.145, 17.145, 56.482]
- Dimensions (mm): 34.29 x 34.29 x 56.492
- Watertight: True; Volume: 52144.0 mm^3; Components: 1
- Total height: 2.224 inches
- Script failed at final print with NameError: name 'EXT' is not defined

## Concepts
- trimesh mesh inspection
- STL geometry validation

## Files
- `/tmp/threaded_standoff.stl`

_Importance: 3 · Confidence: 1_
