---
type: CommandRun
title: dxf-colorize batch test on 4 DXF samples
description: Running palette/hatch colorization in /tmp to check sample DXF support
resource: agentmemory://observation/obs_mulpcwhc_e0639179364c
tags: ["dxf-colorize", "DXF", "palette mode", "hatch", "SPLINE/LWPOLYLINE/POLYLINE geometry", "fill colors", "print PNG verification", "commandrun"]
timestamp: 2026-09-28T20:31:02.253423+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 3
confidence: 1
---
# Summary

A batch test of dxf-colorize on four sample DXF files showed that three lack supported curved/polyline geometry and were skipped, while L10.dxf succeeded with full palette/hatch output. The messages on the other files are not failures since exit codes were 0, but the missing previews for three samples indicate limited geometry support.

## Facts
- Ran dxf-colorize --mode palette --hatch --outdir /tmp on "1 LINE.dxf", "1010.dxf", "L10.dxf", and "141 1000x2000.dxf" from ~/Desktop/DXF/Samples/DXF.
- "1 LINE.dxf", "1010.dxf", and "141 1000x2000.dxf" all printed "no SPLINE/LWPOLYLINE/POLYLINE geometry found" but exited 0.
- "L10.dxf" processed 76 shapes (75 fillable) into 16 distinct colors in palette mode, with verification reporting 1999 distinct fill colors in the print PNG (OK).
- Outputs for L10 were /tmp/L10_colorized.dxf and /tmp/L10_print.png; /tmp/L10_preview.png exists (123K, Sep 28 15:30) and no preview files were created for the other samples.

## Concepts
- dxf-colorize
- DXF
- palette mode
- hatch
- SPLINE/LWPOLYLINE/POLYLINE geometry
- fill colors
- print PNG verification

## Files
- `/tmp/L10_colorized.dxf`
- `/tmp/L10_print.png`
- `/tmp/L10_preview.png`
- `/Users/davec/bin/dxf-colorize`
- `/Users/davec/Desktop/DXF/Samples/DXF/1 LINE.dxf`
- `/Users/davec/Desktop/DXF/Samples/DXF/1010.dxf`
- `/Users/davec/Desktop/DXF/Samples/DXF/L10.dxf`
- `/Users/davec/Desktop/DXF/Samples/DXF/141 1000x2000.dxf`

_Importance: 3 · Confidence: 1_
