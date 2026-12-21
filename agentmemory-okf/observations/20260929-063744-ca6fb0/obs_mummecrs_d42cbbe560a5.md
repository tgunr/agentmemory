---
type: CommandRun
title: dxf-colorize help output captured
description: Ran dxf-colorize --help to view tool documentation
resource: agentmemory://observation/obs_mummecrs_d42cbbe560a5
tags: ["DXF colorization", "CAD color work", "UV printing", "HATCH fills", "polygon flattening", "centroid computation", "commandrun"]
timestamp: 2026-09-29T11:55:57.347863+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

Retrieved the help documentation for the dxf-colorize command-line tool. The tool colorizes DXF entities for CAD/print workflows, is non-destructive, and produces DXF plus PNG/PDF preview outputs. Understanding its modes and output conventions is relevant for any downstream integration or usage of this utility.

## Facts
- dxf-colorize assigns per-shape colors to DXF drawings for UV printing, plotting, or CAD color work
- Supports closed/open SPLINE, LWPOLYLINE, and POLYLINE entities
- Non-destructive: source file is never modified; outputs are new <base>_colorized.* variant files
- Flattens splines/polylines to 2-D polygons, computes area + centroid; largest closed shape (~95% of extents) treated as frame/background excluded from fills
- Modes include unique (golden-angle hues, every shape unique) and palette (cycles fixed palette, avoids touching shapes sharing color via bbox test)
- Outputs: <base>_colorized.dxf (original geometry + per-entity true color, optional HATCH fills), <base>_print.png/pdf (filled shapes on white), <base>_preview.png (outline render)
- Default behavior: mode=unique, outputs written next to source file
- Verifies PNG output by counting distinct fill colors
- Exit code was 0; command succeeded

## Concepts
- DXF colorization
- CAD color work
- UV printing
- HATCH fills
- polygon flattening
- centroid computation

## Files
- `dxf-colorize`

_Importance: 5 · Confidence: 1_
