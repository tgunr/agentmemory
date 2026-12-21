---
type: file_edit
title: Replace polyline bulge approximation with analytic arc expansion
description: Patch to /tmp/hermes-verify-panel-audit-dxf.py
resource: agentmemory://observation/obs_mx9j0u1n_7178bde45fa5
tags: ["DXF bulge arcs", "polyline flattening", "ezdxf", "analytic arc expansion", "file_edit"]
timestamp: 2026-12-04T21:59:34.427947+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 5
confidence: 1
---
# Summary

A patch replaced the previous bulge-handling logic in the DXF audit script. Instead of merely recording bulge presence and using ezdxf path flattening, the new code expands bulge arcs analytically, flattens the resulting arc segments, and uses those vertices as segment endpoints, with validation for segment count mismatch and numerical endpoint uncertainty.

## Facts
- Tool: patch, duration 39ms, status ok, no error
- File modified: /tmp/hermes-verify-panel-audit-dxf.py
- Old code detected DXF polyline bulges and only logged them to bulge_approx before falling back to make_path flattening
- New code analytically expands bulge-bounded arcs, flattens real arc segments, validates virtual segment count vs vertex pairs, and checks endpoint numerical uncertainty
- Unsupported virtual polyline segment types raise ValueError

## Concepts
- DXF bulge arcs
- polyline flattening
- ezdxf
- analytic arc expansion

## Files
- `/tmp/hermes-verify-panel-audit-dxf.py`

_Importance: 5 · Confidence: 1_
