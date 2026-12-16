---
type: discovery
title: Gold Artwork Mapping Implementation Details
description: Reference implementation for /designs/ gold color transformation
resource: agentmemory://observation/obs_mxooql43_65fc1b591804
tags: ["color mapping", "Look-Up Table (LUT)", "luminance-based thresholding", "histogram percentile", "edge dilation", "sRGB to linear conversion", "discovery"]
timestamp: 2026-12-15T12:36:06.627504+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 7
confidence: 1
---
# Summary

The tool output reveals the Python reference implementation for a gold color mapping algorithm used on the /designs/ page. It details the mathematical rules for ground detection, ink calculation, LUT application, and contrast adjustments to ensure visual consistency between offline generation and live JavaScript execution.

## Facts
- Uses a "nearest ground" algorithm to distinguish linework from background.
- Ground candidates are determined from a 2px border ring and image histogram.
- Calculates "ink" value based on luminance distance from the nearest ground candidate.
- Applies a specific gold Look-Up Table (LUT) with a #ffcf40 ramp and midtone lift.
- Includes contrast-enhancement logic: if 99th percentile ink is low, it applies a lift or stretch.
- Implements 1px edge dilation for images > 250px to preserve subpixel linework.
- Uses JS-compatible rounding (half-up) instead of numpy's default half-to-even.

## Concepts
- color mapping
- Look-Up Table (LUT)
- luminance-based thresholding
- histogram percentile
- edge dilation
- sRGB to linear conversion

## Files
- `designs/index.php`

_Importance: 7 · Confidence: 1_
