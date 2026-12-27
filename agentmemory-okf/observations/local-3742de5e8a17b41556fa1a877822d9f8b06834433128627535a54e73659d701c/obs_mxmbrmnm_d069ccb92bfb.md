---
type: file_write
title: Created raster-to-cut-file skill (v1.0.0)
description: Skill for converting raster art into CNC/laser cut-ready DXF/SVG/PDF silhouette panels
resource: agentmemory://observation/obs_mxmbrmnm_d069ccb92bfb
tags: ["CNC laser cutting", "potrace vectorization", "DXF spline construction", "silhouette panel product", "minimum opening width", "4-connectivity component analysis", "file_write"]
timestamp: 2026-12-13T20:57:27.922405+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 7
confidence: 1
---
# Summary

Created a new skill documenting a full pipeline for turning raster concept art into manufacturable cut files. It codifies series-baseline measurement, panel-ratio shaping, minimum-opening simplification, single-component enforcement, potrace tracing, and DXF spline construction with a verification battery. The skill emphasizes matching an existing product series envelope and never overwriting original files.

## Facts
- Skill name raster-to-cut-file, version 1.0.0, author Hermes Agent, license MIT
- Tags: cnc, laser, dxf, potrace, silhouette, product; related skills dxf-vector-files, vectric-cam, svg-cut-screen
- Pipeline uses scripts/series_baseline.py, clean_cut.py, trace_dxf.py, verify_dxf.py
- Panel shaping: widen 16:9 art to ~5:1 band via mirror-stretched wings with seam at flattest ground-line column, ~1.35x stretch
- Minimum opening controlled by binary_closing disk radius r = mm * px_per_mm / 2, with mode='edge' padding to preserve frame border
- Single-part enforced: drop specks, bridge islands with min-width strokes, weld diagonal-only touches until 4-connectivity reports 1 component
- DXF uses one closed degree-3 SPLINE per contour: control points 3n+1, knots [0,0,0,0]+[i,i,i]*(n-1)+[n,n,n,n]; R2007/AC1021, INSUNITS 4 (mm), bbox centred on origin
- potrace flags: -s --flat --turdsize 2 --opttolerance 0.2 --alphamax 1.0; SVG translate(0,H) scale(0.1,-0.1) requires *0.1 on both axes with y flip
- Non-negotiables: measure existing series first, never overwrite series files, do not claim manufacturability from preview

## Concepts
- CNC laser cutting
- potrace vectorization
- DXF spline construction
- silhouette panel product
- minimum opening width
- 4-connectivity component analysis

_Importance: 7 · Confidence: 1_
