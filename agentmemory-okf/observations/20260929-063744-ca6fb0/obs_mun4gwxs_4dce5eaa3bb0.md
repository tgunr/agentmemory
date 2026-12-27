---
type: CommandRun
title: Verify mirrored LWPOLYLINE color symmetry in DXF
description: sym_test_colorized.dxf colorization check failed
resource: agentmemory://observation/obs_mun4gwxs_4dce5eaa3bb0
tags: ["DXF colorization", "mirrored symmetry", "color ramp monotonicity", "commandrun"]
timestamp: 2026-09-29T20:21:49.884778+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 6
confidence: 1
---
# Summary

The verification found that colorization is not symmetric across mirrored geometry and does not monotonically progress from the axis to the edge. This indicates a bug in the DXF colorization logic.

## Facts
- Script queried LWPOLYLINE entities in /tmp/dxf-colorize-test/sym_test_colorized.dxf
- 8 mirrored pairs were checked; 0 had identical RGB values
- Mismatched pair distances included 26.2, 15.8, 17.4, 14.9, 21.0, 36.4, 29.5, and 25.0
- Axis shapes at distance 0.0 had RGB(1,139,228) and RGB(68,220,223)
- Outermost shape at distance 36.4 had RGB(33,181,228)
- Monotonic axis-to-edge color sweep check returned False

## Concepts
- DXF colorization
- mirrored symmetry
- color ramp monotonicity

## Files
- `/tmp/dxf-colorize-test/sym_test_colorized.dxf`

_Importance: 6 · Confidence: 1_
