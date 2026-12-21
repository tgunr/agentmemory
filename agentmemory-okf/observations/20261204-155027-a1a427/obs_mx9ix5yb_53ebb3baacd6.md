---
type: file_edit
title: Patch DXF audit to flatten native curves and flag bulges
description: Successful patch to /tmp/hermes-verify-panel-audit-dxf.py improves curve handling and approximation reporting
resource: agentmemory://observation/obs_mx9ix5yb_53ebb3baacd6
tags: ["ezdxf", "DXF geometry audit", "entity flattening", "polyline bulge approximation", "cubic approximation", "geometric tolerance", "file_edit"]
timestamp: 2026-12-04T21:56:43.235073+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 6
confidence: 1
---
# Summary

A successful patch updated a DXF audit script to use native entity flattening for circles, arcs, splines, and ellipses, while retaining make_path for other entities. Polyline bulges are now recorded in a separate approximation list instead of being certified, improving confidence in geometry checks.

## Facts
- Patch applied successfully to /tmp/hermes-verify-panel-audit-dxf.py with no error; displayed diff was truncated after the modified loop.
- The loop now initializes bulge_approx and appends an entity type plus handle for LWPOLYLINE or 2D POLYLINE entities with a nonzero bulge.
- CIRCLE and ARC use entity flattening with flat tolerance; SPLINE and ELLIPSE use flattening with distance flat and segments 4; other entities still use make_path and flattening with distance flat and segments 4.
- Comments explain that make_path uses cubic approximation for rational or non-clamped splines, circles, and arcs, while ezdxf can convert polyline bulges to cubic curves and ignore tiny bulges, so bulge findings are evidence only.
- Existing validation remains: require at least two flattened points, reject more than 200000 points, and require finite x/y/z coordinates.

## Concepts
- ezdxf
- DXF geometry audit
- entity flattening
- polyline bulge approximation
- cubic approximation
- geometric tolerance

## Files
- `/tmp/hermes-verify-panel-audit-dxf.py`

_Importance: 6 · Confidence: 1_
