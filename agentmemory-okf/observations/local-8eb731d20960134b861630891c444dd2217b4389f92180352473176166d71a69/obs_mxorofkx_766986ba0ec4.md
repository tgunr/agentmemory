---
type: FileRead
title: Read goldmap.py reference implementation
description: Analyzing the gold artwork mapping logic
resource: agentmemory://observation/obs_mxorofkx_766986ba0ec4
tags: ["gold artwork mapping", "LUT (Look-Up Table)", "sRGB to linear conversion", "luminance thresholding", "histogram percentile lifting", "nearest ground algorithm", "fileread"]
timestamp: 2026-12-15T13:58:24.993915+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 7
confidence: 1
---
# Summary

The file `goldmap.py` contains the reference implementation for mapping artwork to a gold aesthetic. It is designed to match the existing JavaScript implementation used in production to ensure identical results for offline verification and pre-generation.

## Facts
- The module reproduces a JavaScript-based gold mapping rule used on /designs/.
- Uses a "nearest ground" algorithm based on 2px border rings and image histograms.
- Implements custom sRGB/Linear conversions and a specific LUT (Look-Up Table) for gold color.
- Includes specific ink/luminance logic: L < g (darker) vs L > g (lighter) calculations.
- Includes contrast lifting (99th percentile) to ensure visibility of low-contrast art.
- Uses `_round` to mimic JavaScript's Math.round (half-up) instead of NumPy's default.

## Concepts
- gold artwork mapping
- LUT (Look-Up Table)
- sRGB to linear conversion
- luminance thresholding
- histogram percentile lifting
- nearest ground algorithm

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/deliverables/goldmap.py`

_Importance: 7 · Confidence: 1_
