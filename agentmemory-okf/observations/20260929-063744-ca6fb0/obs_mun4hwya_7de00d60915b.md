---
type: CommandRun
title: dxf-colorize ramp symmetry color verification
description: Tool test for symmetric DXF ramp colorization
resource: agentmemory://observation/obs_mun4hwya_7de00d60915b
tags: ["DXF colorization", "ezdxf", "matplotlib colormap", "symmetrical drawing", "true color", "color ramp", "RGB rounding discrepancy", "commandrun"]
timestamp: 2026-09-29T20:22:36.559514+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 6
confidence: 1
---
# Summary

The dxf-colorize tool compiled successfully and processed sym_test.dxf in ramp symmetrical mode, matching all 18 shapes to a 90-degree symmetry axis and assigning 9 distinct colors. Verification found mirrored pairs identical and edge color correct, but only 6/18 shapes exactly matched an independent matplotlib colormap due to small RGB rounding differences.

## Facts
- Compiled dxf-colorize with Python 3.13.2 py_compile successfully and printed COMPILE OK.
- Ran dxf-colorize sym_test.dxf --mode ramp --symmetrical --outdir /tmp/dxf-colorize-test and the command exited 0.
- Reported symmetry axis 90.0 degrees through (50.0, 45.4), with 18/18 shapes matched.
- Reported 18 shapes (18 fillable) mapped to 9 distinct colors in ramp mode.
- Print PNG verification reported 1999 distinct fill colors and OK.
- Independent check against a matplotlib LinearSegmentedColormap from #1A237E, #0091EA, and #64FFDA found exact cmap-match 6/18.
- Mismatches were off by one RGB level at normalized distances t=0.408, 0.434, 0.578, 0.688, 0.722, and 0.812.
- Mirrored pairs were identical 8/8, and edge color was RGB(100,255,218), equal to #64FFDA.

## Concepts
- DXF colorization
- ezdxf
- matplotlib colormap
- symmetrical drawing
- true color
- color ramp
- RGB rounding discrepancy

## Files
- `/Users/davec/usr/bin/dxf-colorize`
- `/tmp/dxf-colorize-test/sym_test.dxf`
- `/tmp/dxf-colorize-test/sym_test_colorized.dxf`

_Importance: 6 · Confidence: 1_
