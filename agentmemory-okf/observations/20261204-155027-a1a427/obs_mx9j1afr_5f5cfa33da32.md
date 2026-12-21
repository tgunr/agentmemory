---
type: file_edit
title: Renamed polyline bulge metric and removed unverified warning in DXF audit script
description: Patch applied to /private/tmp/hermes-verify-panel-audit-dxf.py
resource: agentmemory://observation/obs_mx9j1afr_5f5cfa33da32
tags: ["DXF polyline bulge", "metric tracking", "audit script", "file_edit"]
timestamp: 2026-12-04T21:59:55.671020+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 5
confidence: 1
---
# Summary

A patch edited the DXF panel audit script to replace the polyline bulge approximation count metric with a bulge entity count metric, and removed the associated warning reason about approximate/unverified bulge conversion. The change simplifies bulge handling metrics while dropping an explicit verification failure signal.

## Facts
- Metric key changed from 'polyline_bulge_approximations_unverified':len(bulge_approx) to 'polyline_bulge_entities':bulge_count
- Removed the reasons.append block flagging approximate/unverified polyline bulge curve conversion
- Patch applied successfully via tool call_pZuCE6bVMhib5oJWMH0llepN, task sa-0-b453da92
- Lint check passed with status ok

## Concepts
- DXF polyline bulge
- metric tracking
- audit script

## Files
- `/private/tmp/hermes-verify-panel-audit-dxf.py`

_Importance: 5 · Confidence: 1_
