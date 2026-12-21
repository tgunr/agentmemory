---
type: file_edit
title: Patch DXF audit script to track bulge approximations
description: Edit to /tmp/hermes-verify-panel-audit-dxf.py during DXF panel audit verification
resource: agentmemory://observation/obs_mx9ixcn7_819fc9bf66cb
tags: ["DXF entity flattening", "polyline bulge approximation", "verification metrics", "file_edit"]
timestamp: 2026-12-04T21:56:51.907867+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 5
confidence: 1
---
# Summary

The patch updated a DXF verification script so closed-entity counting uses an existing variable and so unverified polyline bulge conversions are surfaced as a metric and a reason. This improves audit transparency by flagging geometry that was approximated rather than verified.

## Facts
- Changed closed-path detection from getattr(path,'is_closed',False) to a precomputed is_closed variable in the entity-flattening loop.
- Added metrics key polyline_bulge_approximations_unverified set to len(bulge_approx).
- Added reasons.append warning noting approximate/unverified polyline bulge curve conversion, listing up to first 5 entries.
- Patch applied successfully with lint status ok; file /private/tmp/hermes-verify-panel-audit-dxf.py modified.

## Concepts
- DXF entity flattening
- polyline bulge approximation
- verification metrics

## Files
- `/private/tmp/hermes-verify-panel-audit-dxf.py`

_Importance: 5 · Confidence: 1_
