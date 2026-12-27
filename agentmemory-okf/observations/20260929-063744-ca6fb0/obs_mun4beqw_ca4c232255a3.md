---
type: FileRead
title: Read dxf-colorize argument parsing and DXF true-color export
description: Lines 355-424 of /Users/davec/usr/bin/dxf-colorize
resource: agentmemory://observation/obs_mun4beqw_ca4c232255a3
tags: ["DXF true color", "ezdxf", "matplotlib Agg", "polygon shoelace area", "frame detection", "HATCH fill", "CLI argparse", "fileread"]
timestamp: 2026-09-29T20:17:33.024955+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 3
confidence: 1
---
# Summary

The read covered the latter half of dxf-colorize, showing CLI options and the core colorization/export flow. It reveals that the tool loads polygon geometry, assigns colors by mode, and writes true-color DXF entities, bumping old R2000 files to R2004 when needed so colors survive.

## Facts
- The CLI supports --color-names to list built-in palette names or "all" for CSS color names, --outdir to choose the output directory defaulting next to the source, --hatch to add solid HATCH fills, and --help.
- With --help or no input it calls show_help and exits 0 for --help or 1 otherwise; color-name mode imports matplotlib, calls show_color_names, and exits 0.
- For colorization it imports matplotlib with the Agg backend, pyplot, PatchCollection, MplPoly, and ezdxf.colors.rgb2int.
- The input path is resolved absolutely and checked as a file; the output directory defaults to the source directory, and the base name has "_colorized" removed.
- Geometry is loaded by load_polygons; if no SPLINE/LWPOLYLINE/POLYLINE entities are found, it exits with "no SPLINE/LWPOLYLINE/POLYLINE geometry found".
- If the DXF version is below AC1018 (R2000/AC1015), it prints a note and sets doc.dxfversion to AC1018 (R2004) because true color group code 420 is only exported for R2004+ and ezdxf would otherwise silently drop it.
- Each entity becomes an item with entity, points, shoelace area, and closed flag; the bounding-box extent area is computed, and closed entities with area at least 95% of extent are marked is_frame.
- assign(args.mode, items, args.palette, args) computes colors; output reports shape count, closed non-frame fillable count, distinct color count, and mode, and outline mode sets outline_only.
- True colors are assigned to every item entity via it['e'].dxf.true_color = rgb2int(c). Short/degenerate entities with fewer than 3 flattened points are not in items; remaining SPLINE/LWPOLYLINE/POLYLINE entities without a source true_color are tinted with colors[0].

## Concepts
- DXF true color
- ezdxf
- matplotlib Agg
- polygon shoelace area
- frame detection
- HATCH fill
- CLI argparse

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 3 · Confidence: 1_
