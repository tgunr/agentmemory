---
type: CommandRun
title: 3D model z-offset penetration sweep
description: Python execution parsed two 3D objects and tested object 2 against object 1 across z offsets
resource: agentmemory://observation/obs_mwje9u57_2ce7da7b1027
tags: ["3D model parsing", "triangle closest point query", "spatial grid indexing", "signed distance and penetration detection", "z-axis sweep validation", "commandrun"]
timestamp: 2026-11-16T15:04:35.793959+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 5
confidence: 1
---
# Summary

A Python script parsed a 3D model, built a triangle query structure for object 1, and swept object 2 vertices at scale 1 through z offsets from -6 to +6. Overlap remained present at every tested offset, with zero minimum gap and substantial penetration counts, so the model pair is not separated by simple z translation. These results are useful for evaluating placement, collision, or fit between the two objects.

## Facts
- The script read /tmp/mw3mf/3D/3dmodel.model and parsed vertices and triangles for objects with IDs 1 and 2 using regular expressions and NumPy.
- It built a triangle spatial grid for object 1 with cell size 3.0 and queried vertices from object 2 sampled every 5th vertex after scaling by 1.0 and adding a z offset dz.
- The closest-point-on-triangle computation returned distance and signed surface normal dot value; penetration was flagged when signed distance was negative and distance was below 2.0.
- The sweep covered dz from -6.0 to +6.0 in 1.0 increments; minimum gap was 0.000 at every offset.
- Maximum penetration values by dz were 1.99, 2.00, 2.00, 2.00, 2.00, 1.96, 1.96, 1.97, 1.99, 1.99, 1.99, 1.97, and 1.70 for dz -6 through +6 respectively.
- Penetrating point counts by dz were 519, 637, 650, 741, 768, 742, 690, 683, 571, 655, 933, 959, and 978 for dz -6 through +6 respectively.
- Execution completed with exit code 0 in 3.74 seconds.

## Concepts
- 3D model parsing
- triangle closest point query
- spatial grid indexing
- signed distance and penetration detection
- z-axis sweep validation

## Files
- `/tmp/mw3mf/3D/3dmodel.model`

_Importance: 5 · Confidence: 1_
