---
type: Observation
title: Raster-to-cut-file skill: CNC/laser DXF conversion pipeline
description: Skill documentation loaded for turning raster art into cut-ready DXF/SVG/PDF for silhouette panels.
resource: agentmemory://observation/obs_mxv75z42_fe5cbafe6226
tags: ["CNC/laser cut file generation", "DXF/SVG conversion", "potrace vectorization", "binary closing mask cleanup", "4-connectivity single-part check", "SVG path parsing with svg.path", "cubic spline DXF tracing", "observation"]
timestamp: 2026-12-20T01:58:34.754549+00:00
source: agentmemory
session_id: local-0a68087f74d12f1eb888e5849c0b0fa42bcc14d0586759975d74d358f69ea853
importance: 6
confidence: 1
---
# Summary

A skill view loaded the raster-to-cut-file documentation for converting raster art into CNC/laser cut files. The skill defines a strict measurement-driven pipeline: baseline existing series, mirror-stretch to panel ratio, morphological cleanup with an explicit minimum opening, single-part connectivity enforcement, potrace tracing, and DXF spline emission. This matters because it enforces consistent product sizing and manufacturability rather than relying on visual previews.

## Facts
- Skill "raster-to-cut-file" v1.0.0 by Hermes Agent (MIT), tags cnc, laser, dxf, potrace, silhouette, product; related skills dxf-vector-files, vectric-cam, svg-cut-screen.
- Non-negotiables: measure the existing series first (size, ratio, units, entity types, stroke widths, hole density in mm) as pass/fail envelope; never overwrite a series file — write next number or descriptive name; do not claim manufacturability from a preview, numeric checks are the evidence.
- Pipeline step 1: baseline with scripts/series_baseline.py reporting size, INSUNITS, entity types, per-pixel stroke/hole statistics in mm.
- Pipeline step 2: shape art to panel ratio using mirror-stretched wings — flip the art's outer strip and butt mirror axis against the seam; a 16:9 model asked for a 5:1 band yields about 3:1, so widen via flipped outer strip, nudge seam to flattest ground-line column, stretch wing about 1.35x; cloned landmarks near seam are a design critique, not a defect.
- Pipeline step 3: simplify with scripts/clean_cut.py — binary_closing the black mask with disk radius r fills white gaps narrower than about 2r (r in px = mm * px_per_mm / 2), choose r by matching series hole-width distribution; pad mask with mode='edge' before closing or closing eats the frame border.
- Pipeline step 4: make one piece — drop specks below minimum area, bridge each remaining island to main body with a stroke of minimum feature width (designer-style stem), then weld diagonal-only corner-to-corner touches because they are one component for 8-connectivity but a knife point in material; iterate until 4-connectivity reports 1 component.
- Pipeline step 5: trace with potrace -s --flat --turdsize 2 --opttolerance 0.2 --alphamax 1.0 in.pbm.
- Pipeline step 6: build DXF by parsing SVG with svg.path, converting Line to a cubic with control points at 1/3 and 2/3, emitting one closed degree-3 SPLINE per contour (output truncated after this point).

## Concepts
- CNC/laser cut file generation
- DXF/SVG conversion
- potrace vectorization
- binary closing mask cleanup
- 4-connectivity single-part check
- SVG path parsing with svg.path
- cubic spline DXF tracing

## Files
- `scripts/series_baseline.py`
- `scripts/clean_cut.py`
- `scripts/trace_dxf.py`

_Importance: 6 · Confidence: 1_
