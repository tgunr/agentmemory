---
type: discovery
title: Fix for gold-on-black rendering failures
description: Resolution of QA report t_aa4dba71 regarding incorrect gold/black ratios
resource: agentmemory://observation/obs_mxoshgym_88760899e65a
tags: ["luminance spread", "full-bleed texture detection", "separable box blur", "percentile-based thresholding", "LUT (Look-Up Table)", "thumbnail regeneration", "discovery"]
timestamp: 2026-12-15T14:20:59.806349+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 7
confidence: 1
---
# Summary

The user identified and fixed a rendering bug where full-bleed textures resulted in 100% gold frames due to improper ground mapping. By implementing a specific 'texture path' detection logic based on pixel luminance flatness, the system can now correctly render a black background even for textures without distinct flat fields.

## Facts
- Three specific assets (Flow.png, resizer.png, and monsterypodkladki.dxf.png) were causing incorrect color ratios or invisibility.
- Full-bleed textures were being incorrectly identified as having a "ground," causing the gold color to flood the entire frame.
- A new texture path implementation in /alpha/sites/cc/designs/index.php addresses full-bleed detection using luminance spread and flat pixel percentage.
- The fix uses a 3-pass separable box blur (radius 12) and a 40th-percentile floor to maintain black ground while preserving texture contours.
- Thumbnail regeneration fixed a blank white PNG issue caused by a failed DXF render.

## Concepts
- luminance spread
- full-bleed texture detection
- separable box blur
- percentile-based thresholding
- LUT (Look-Up Table)
- thumbnail regeneration

## Files
- `/alpha/sites/cc/designs/index.php`
- `work/newgold.py`

_Importance: 7 · Confidence: 1_
