---
type: file_edit
title: Add fallback tint for short/degenerate DXF entities
description: Patch to dxf-colorize handles entities skipped by shape analysis
resource: agentmemory://observation/obs_mummasku_93a8d0307a97
tags: ["DXF colorization", "ezdxf true_color attribute", "degenerate geometry handling", "fallback color assignment", "file_edit"]
timestamp: 2026-09-29T11:53:11.212243+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

Patched the DXF colorization script so short or degenerate entities that shape analysis skips (fewer than 3 flattened points) no longer remain black in dark-background renders; they now receive the mode's lead color unless the source already specified a true color. A note is printed reporting how many such entities were tinted.

## Facts
- Added a loop over `doc.modelspace()` after the primary per-entity coloring pass
- Targets entities of type SPLINE, LWPOLYLINE, POLYLINE whose `true_color` attribute is None
- Such entities have fewer than 3 flattened points, are excluded from `items`, and would otherwise retain ACI 7 (black on a dark outline render)
- Fallback color is `rgb2int(colors[0])`, i.e. the mode's lead color
- Counts tinted entities in `tinted` and prints a note: "note: tinted {tinted} short/degenerate entities skipped by shape analysis"
- Pre-existing color is preserved (only tinted when `true_color` is None)
- Patch applied successfully at /Users/davec/usr/bin/dxf-colorize, near line 331; no linter available

## Concepts
- DXF colorization
- ezdxf true_color attribute
- degenerate geometry handling
- fallback color assignment

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 4 · Confidence: 1_
