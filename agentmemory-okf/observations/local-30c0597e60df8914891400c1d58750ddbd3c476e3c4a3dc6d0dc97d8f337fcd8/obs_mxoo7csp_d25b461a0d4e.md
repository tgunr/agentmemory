---
type: discovery
title: Reference implementation of gold artwork mapping
description: Technical documentation and Python implementation of the gold color algorithm
resource: agentmemory://observation/obs_mxoo7csp_d25b461a0d4e
tags: ["color mapping algorithm", "Look-Up Table (LUT)", "luminance-based ink", "edge dilation", "sRGB to linear conversion", "discovery"]
timestamp: 2026-12-15T12:21:09.385052+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 7
confidence: 1
---
# Summary

The user provided a reference Python implementation of the "gold artwork mapping" logic used on the /designs/ page. This documentation explains how the system detects background "ground" pixels and transforms linework into a gold aesthetic using a specific LUT and luminance-based ink math.

## Facts
- The algorithm converts design linework into gold based on proximity to "ground" colors found in a 2px border ring.
- Ground candidates are determined by the median of dark (< 128) and light (>= 128) pixels in the border.
- Ink calculation uses a non-linear distance from the ground: (g - L) / g for darker or (L - g) / (255 - g) for lighter.
- A specific gold Look-Up Table (LUT) is used for the #ffcf40 ramp with midtone lift.
- Includes an edge dilation step for images > 250px to prevent subpixel linework loss during downscaling.

## Concepts
- color mapping algorithm
- Look-Up Table (LUT)
- luminance-based ink
- edge dilation
- sRGB to linear conversion

## Files
- `designs/index.php`

_Importance: 7 · Confidence: 1_
