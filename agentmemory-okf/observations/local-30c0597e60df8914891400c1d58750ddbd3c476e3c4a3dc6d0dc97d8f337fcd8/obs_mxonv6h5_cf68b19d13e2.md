---
type: Observation
title: Design page gold renderer offline reproduction
description: Python script for simulating gold color LUT and luminance mapping
resource: agentmemory://observation/obs_mxonv6h5_cf68b19d13e2
tags: ["LUT (Look-Up Table)", "sRGB to Linear conversion", "Luminance mapping", "Background-aware rendering", "Median luminance", "observation"]
timestamp: 2026-12-15T12:11:41.321179+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 6
confidence: 1
---
# Summary

The user provided a Python implementation to offline-reproduce the "gold renderer" used on the designs-page. This is intended to compare the legacy v1 mapping (based on light-only histograms) against a new v2 background-aware mapping using border luminance.

## Facts
- V1 (legacy) uses a histogram-based 'backgroundDark' hack for mapping.
- V2 (proposed) uses a 2px border ring median luminance (Lbg) for background-aware mapping.
- The script reproduces the shipped gold Look-Up Table (LUT) using sRGB and linear color space conversions.
- The core gold color constant is GOLD = (255, 207, 64).

## Concepts
- LUT (Look-Up Table)
- sRGB to Linear conversion
- Luminance mapping
- Background-aware rendering
- Median luminance

## Files
- `designs/index.php`

_Importance: 6 · Confidence: 1_
