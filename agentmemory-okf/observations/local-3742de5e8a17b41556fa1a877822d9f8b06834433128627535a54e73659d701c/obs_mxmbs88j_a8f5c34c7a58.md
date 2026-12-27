---
type: CommandRun
title: Raster-to-cut pipeline test on 02_art_5x1.png
description: Runs clean_cut → trace_dxf → verify_dxf via raster-to-cut-file skill scripts
resource: agentmemory://observation/obs_mxmbs88j_a8f5c34c7a58
tags: ["raster-to-vector conversion", "DXF tracing", "cut file verification", "IoU fidelity check", "commandrun"]
timestamp: 2026-12-13T20:57:55.891272+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 5
confidence: 1
---
# Summary

The full raster-to-cut pipeline ran successfully on 02_art_5x1.png with no errors. Cleaned raster, traced 144 contours into a DXF, and verification confirmed near-perfect fidelity (IoU 0.99366) with zero audit errors.

## Facts
- Input 02_art_5x1.png processed at 400 px/mm scale with 0.95 mm closing radius
- clean_cut produced skill_test.pbm (660x3366), black 69.42%, 1 dropped speck, 2 welded 4-conn touches
- trace_dxf produced skill_test.dxf: 144 contours, 2051 segments, 400.00x78.43 mm, 144 splines, audit 0 errors
- verify_dxf IoU 0.99366 (vector 69.52% black vs raster 69.44% black)
- 143 holes (median 1.77 mm, 18 under 1 mm); stroke p1 0.17, p10 1.20, median 7.41 mm
- Components: 8-conn 1, 4-conn 2 (rasteriser slivers 2-4 px)
- Output preview saved as skill_test.png (926x4722)

## Concepts
- raster-to-vector conversion
- DXF tracing
- cut file verification
- IoU fidelity check

## Files
- `/tmp/lp5/02_art_5x1.png`
- `/tmp/lp5/skill_test.pbm`
- `/tmp/lp5/skill_test.dxf`
- `/tmp/lp5/skill_test.png`
- `/tmp/lp5/02_cut_preview.png`

_Importance: 5 · Confidence: 1_
