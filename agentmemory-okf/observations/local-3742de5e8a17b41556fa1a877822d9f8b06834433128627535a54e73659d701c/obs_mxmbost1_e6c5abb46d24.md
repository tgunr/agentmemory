---
type: CommandRun
title: Run clean/vect/verify pipeline on dog walk DXF
description: Full three-stage image-to-vector pipeline succeeded with high IoU
resource: agentmemory://observation/obs_mxmbost1_e6c5abb46d24
tags: ["image-to-vector pipeline", "DXF spline vectorization", "IoU verification", "commandrun"]
timestamp: 2026-12-13T20:55:15.925251+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 4
confidence: 1
---
# Summary

Executed the clean.py -> vect.py -> verify.py pipeline on the dog walk image. Cleaning removed a speck and welded 4-conn touches, vectorization produced 144 closed splines with zero audit errors, and verification confirmed 0.99366 IoU against the traced mask. Pipeline completed successfully.

## Facts
- Cleaning stage: 4-connected components reduced to 1, black fraction 0.694, wrote /tmp/lp5/02_cut.pbm (660x3366)
- Vectorization: 144 contours, 2051 segments, bbox 3366x660 px (400.00x78.43 mm), saved /tmp/lp5/02_dog_walk_5x1.dxf
- DXF audit: 0 errors, 0 fixes, 144 splines all closed, layers ['0', 'Defpoints', 'layer 1'], insunits 4
- Verification: IoU vs traced mask 0.99366, vector 69.52% black, raster 69.44% black
- Stroke width mm: p1 0.169, p5 0.611, p10 1.198, median 7.41
- Black components: 8-conn 1, 4-conn 2; saved /tmp/lp5/5_dog_walk.png (926x4722)
- Exit code 0, no errors

## Concepts
- image-to-vector pipeline
- DXF spline vectorization
- IoU verification

## Files
- `/tmp/lp5/clean.py`
- `/tmp/lp5/vect.py`
- `/tmp/lp5/verify.py`
- `/tmp/lp5/02_cut.pbm`
- `/tmp/lp5/02_dog_walk_5x1.dxf`
- `/tmp/lp5/5_dog_walk.png`

_Importance: 4 · Confidence: 1_
