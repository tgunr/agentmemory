---
type: Observation
title: Python script for ground-aware gold mapping audit
description: Analysis of 227 audited thumbnails for luminance and coverage metrics
resource: agentmemory://observation/obs_mxoo33kr_429dd2c19319
tags: ["color space conversion (sRGB/Linear)", "luminance analysis", "ground detection", "LUT (Look-Up Table)", "percentile-based ink calculation", "observation"]
timestamp: 2026-12-15T12:17:50.811844+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 5
confidence: 1
---
# Summary

The user provided a Python script designed to evaluate how well 'gold' color mappings match the ground truth in audited thumbnails. It analyzes luminance distribution and coverage to validate candidate mapping strategies.

## Facts
- Calculates metrics (corner luminance, coverage, ink p50/p90) for candidate gold mappings.
- Uses a specific LUT (Look-Up Table) construction for gold color conversion (sRGB/Linear).
- Classifies thumbnails into A/C/D/L based on ID sets.
- Implements ground detection via border pixel median clustering (dark vs. light).

## Concepts
- color space conversion (sRGB/Linear)
- luminance analysis
- ground detection
- LUT (Look-Up Table)
- percentile-based ink calculation

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/audit/inventory_raw.json`

_Importance: 5 · Confidence: 1_
