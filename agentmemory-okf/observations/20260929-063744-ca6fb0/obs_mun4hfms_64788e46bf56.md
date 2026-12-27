---
type: CommandRun
title: DXF colorization accuracy test: only 2/18 shapes match expected colormap
description: Verified colorized DXF against LinearSegmentedColormap ramp in /tmp/dxf-colorize-test
resource: agentmemory://observation/obs_mun4hfms_64788e46bf56
tags: ["DXF colorization", "colormap verification", "LinearSegmentedColormap", "true_color", "commandrun"]
timestamp: 2026-09-29T20:22:14.106302+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 6
confidence: 1
---
# Summary

A verification script checked that colorized LWPOLYLINE shapes in sym_test_colorized.dxf follow the expected three-stop colormap linearly by distance from x=50. Only 2 of 18 shapes matched; the rest diverged, including center-axis shapes receiving middle/end colormap stops instead of the first stop. This indicates the colorization implementation's rate or t calculation differs from the assumed linear distance normalization.

## Facts
- Command read sym_test_colorized.dxf and checked 18 LWPOLYLINE shapes against cmap from #1A237E to #0091EA to #64FFDA
- Colorization assumed t = abs(cx - 50.0) / max_dist with linear rate 50
- Only 2/18 shapes matched expected RGB exactly; 16 mismatches reported
- At t=0.000 (center axis), expected first stop (26,35,126) but actuals were middle stop (0,145,233) and end stop (100,255,218)
- Shapes appear in symmetric pairs around x=50 (9 unique t values x 2)
- Mismatches indicate actual colorization uses a different rate or t-parameterization than the test assumption

## Concepts
- DXF colorization
- colormap verification
- LinearSegmentedColormap
- true_color

## Files
- `/tmp/dxf-colorize-test/sym_test_colorized.dxf`

_Importance: 6 · Confidence: 1_
