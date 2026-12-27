---
type: file_edit
title: Add symmetrical mirror-axis color ramping to dxf-colorize
description: Patch applied to /Users/davec/usr/bin/dxf-colorize
resource: agentmemory://observation/obs_mun4ftko_36bdb0b134cc
tags: ["color ramp", "mirror symmetry", "symmetry axis", "dxf-colorize", "matplotlib colormap", "file_edit"]
timestamp: 2026-09-29T20:20:58.864360+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

A patch added mirror-symmetry-aware color ramping to the dxf-colorize script. When --symmetrical is passed, the script detects a symmetry axis, computes each shape's signed distance from the axis center, and normalizes independently per side so mirrored shapes receive identical colors. Without the flag, the original diagonal sweep is used. The --ramp-rate value is also validated to be between 0 and 100.

## Facts
- Added --symmetrical flag support using find_symmetry_axis(items) to detect a mirror-symmetry axis
- Computes signed distance d along the axis from the center point and normalizes each side independently so mirrored shapes get identical colors
- Validates --ramp-rate must be between 0 and 100 (exclusive), dying otherwise
- Falls back to original diagonal sweep (cents[:,0] + cents[:,1]) when --symmetrical is not set
- ramp_rate exponent semantics: 50 linear, 25 front-loaded, 75 back-loaded
- Prints symmetry axis angle in degrees through center point with matched/total shape count
- File modified: /Users/davec/usr/bin/dxf-colorize; patch succeeded; lint skipped (no linter)

## Concepts
- color ramp
- mirror symmetry
- symmetry axis
- dxf-colorize
- matplotlib colormap

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 5 · Confidence: 1_
