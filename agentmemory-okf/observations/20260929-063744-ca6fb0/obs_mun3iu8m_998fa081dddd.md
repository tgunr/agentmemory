---
type: FileRead
title: Read dxf-colorize script lines 359-408
description: /Users/davec/usr/bin/dxf-colorize (500 lines, 22542 bytes, truncated at offset 409)
resource: agentmemory://observation/obs_mun3iu8m_998fa081dddd
tags: ["DXF colorization", "matplotlib Agg backend", "ezdxf", "true color group code 420", "shoelace formula", "AC1018 R2004 version bump", "fileread"]
timestamp: 2026-09-29T19:55:20.079893+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

Read a segment of the dxf-colorize Python script covering its core processing flow: argument handling for color names and help, matplotlib/ezdxf imports, input validation, DXF version upgrade to R2004 for true color persistence, polygon loading, area/frame detection via shoelace formula, color assignment through assign(), and summary output. The script colorizes DXF SPLINE/LWPOLYLINE/POLYLINE entities.

## Facts
- Lines 360-363: lazy-imports matplotlib only when args.color_names is set, then calls show_color_names() and exits
- Lines 365-367: shows help and exits if args.showhelp or no input provided
- Lines 369-374: imports matplotlib with Agg backend, PatchCollection, MplPoly, and rgb2int from ezdxf.colors
- Lines 376-380: resolves absolute input path, validates file existence via os.path.isfile, creates output directory with os.makedirs(exist_ok=True)
- Line 381: strips '_colorized' suffix from output basename
- Line 383: calls load_polygons(src) returning doc and ents; dies with 'no SPLINE/LWPOLYLINE/POLYLINE geometry found' if empty
- Lines 387-393: bumps DXF version to AC1018 (R2004) if doc.dxfversion < 'AC1018' so true color (group code 420) persists on save
- Lines 395-403: builds item dicts with entity, pts, shoelace area, closed flag; marks closed items as frames if area >= 0.95 * bounding extents area
- Lines 405-408: calls assign(args.mode, items, args.palette, args), then prints shape count, fillable count, distinct color count, and mode

## Concepts
- DXF colorization
- matplotlib Agg backend
- ezdxf
- true color group code 420
- shoelace formula
- AC1018 R2004 version bump

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 4 · Confidence: 1_
