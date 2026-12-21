---
type: CommandRun
title: dxf-colorize --help: DXF per-shape colorization tool usage
description: CLI help output for /Users/davec/bin/dxf-colorize
resource: agentmemory://observation/obs_mx99nxjj_206a1d0dedb6
tags: ["DXF colorization", "CLI option reference", "SPLINE/LWPOLYLINE/POLYLINE flattening", "per-entity true color", "HATCH fills", "colormap modes (viridis, plasma)", "non-destructive output", "commandrun"]
timestamp: 2026-12-04T17:37:35.887522+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 3
confidence: 1
---
# Summary

The agent inspected the CLI help for the custom dxf-colorize utility, learning its non-destructive DXF colorization pipeline, the set of color-assignment modes (unique, palette, size, viridis, ramp, random, solid, outline), and the three generated output artifacts per run. This confirms the tool's interface and default behavior before invoking it on a drawing. Help text was truncated partway through the --symmetrical option.

## Facts
- Command run: /Users/davec/bin/dxf-colorize --help (status ok, 2026ms, timeout 15)
- Purpose: assign per-shape colors to DXF drawings (closed/open SPLINE, LWPOLYLINE, POLYLINE entities) for UV printing, plotting, or CAD color work
- Non-destructive: source file is never modified; outputs are new <base>_colorized.* variant files
- Pipeline: flatten splines/polylines to 2-D polygons, compute area + centroid, treat a closed shape covering ~95% of drawing extents as the "frame" (excluded from fills but still colored in DXF), then assign colors per --mode
- Outputs: <base>_colorized.dxf (original geometry + per-entity true color; --hatch adds solid HATCH fills), <base>_print.png/pdf (shapes filled with assigned colors on white, big shapes first, small on top), <base>_preview.png (outline render)
- Verification step counts distinct fill colors in the PNG
- Default behavior with only an input file: mode=unique (every shape a unique vibrant color via golden-angle hues), outputs written next to the source file
- Usage: dxf-colorize <input.dxf> [options]; any file extension accepted (tool checks content, not name)
- --mode values: unique (default), palette, size, viridis, ramp, random, solid, outline
- palette mode cycles a fixed 16-color vibrant palette and avoids giving touching shapes the same color (bbox test)
- size mode = plasma colormap by shape size; viridis mode = viridis colormap by x+y position
- ramp mode = spatial gradient sweeping through --ramp-colors stops across the drawing; --symmetrical makes each side of a detected mirror axis sweep outward from the axis
- random mode = shuffled pastel palette; solid mode = single --color for all shapes
- outline mode = PNG render only, dark background with cyan-tinted outlines (override tint with --color; no print PNG/PDF produced)
- --palette SPEC: comma-separated hex colors or text file with one hex color per line
- --ramp-colors SPEC: comma-separated hex gradient stops, e.g. "#1A237E,#0091EA,#64FFDA"; default deep indigo -> azure -> aqua-green
- --ramp-rate PCT: percent of drawing where gradient is 50% transitioned; 50=linear (default), 25=fast change in first quarter, 75=opposite
- Help output was truncated after the --symmetrical option description

## Concepts
- DXF colorization
- CLI option reference
- SPLINE/LWPOLYLINE/POLYLINE flattening
- per-entity true color
- HATCH fills
- colormap modes (viridis, plasma)
- non-destructive output

## Files
- `/Users/davec/bin/dxf-colorize`

_Importance: 3 · Confidence: 1_
