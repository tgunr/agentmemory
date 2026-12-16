---
type: FileRead
title: Read goldmap.py reference implementation
description: Analyzing the gold artwork mapping algorithm
resource: agentmemory://observation/obs_mxop3qlu_ef7b391465a9
tags: ["luminance mapping", "LUT (Look-Up Table)", "histogram percentile", "color space conversion (sRGB to Linear)", "half-up rounding", "fileread"]
timestamp: 2026-12-15T12:46:20.274826+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 6
confidence: 1
---
# Summary

The user read the reference implementation of the gold mapping logic. This script is used to reproduce the visual effect of turning linework into gold based on background luminance, ensuring parity with the live JavaScript implementation.

## Facts
- The module reproduces a JavaScript-based gold mapping rule used on /designs/.
- The algorithm uses a "nearest ground" approach based on luminance (L) and ground candidates (g).
- Ink calculation: L < g ? (g - L) / g : (L - g) / (255 - g).
- Includes a specific gold LUT (#ffcf40 ramp) and luminance lifting logic based on the 99th percentile of ink.
- Uses custom rounding (_round) to match JS Math.round (half-up) behavior instead of numpy's default.

## Concepts
- luminance mapping
- LUT (Look-Up Table)
- histogram percentile
- color space conversion (sRGB to Linear)
- half-up rounding

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/deliverables/goldmap.py`

_Importance: 6 · Confidence: 1_
