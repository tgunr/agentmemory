---
type: FileRead
title: Read multiboard_gapfill.py stacked-print gap filler
description: G-code post-processor that inserts sacrificial separator layers between stacked objects
resource: agentmemory://observation/obs_mupjsiq4_62277bc91fa4
tags: ["G-code post-processing", "stacked print gap fill", "PrusaSlicer", "Cura", "sacrificial separator layer", "tool change", "relative and absolute extrusion", "layer plane detection", "fileread"]
timestamp: 2026-10-01T13:06:17.929251+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The read exposed the full design and CLI of a G-code post-processor that adds sacrificial separator layers between stacked prints. It is useful for understanding gap detection, extruder selection, extrusion-mode rebase, and integration with PrusaSlicer or Cura.

## Facts
- multiboard_gapfill.py inserts a separator layer into the vertical air gap between stacked objects in sliced G-code from PrusaSlicer or Cura.
- The slicer leaves a one-layer air gap when objects are stacked; the tool copies the lower object's top layer to the gap plane using a different extruder as a sacrificial separator sheet that supports the upper object and snaps free of both.
- Gap detection order: auto-detect a missing plane between consecutive layers when the plane jump exceeds 1.5x median spacing; --z-gap Z fills that plane; --stride H assumes objects H tall from Z=0 and inserts separators at k*H - layer_height for every missing plane.
- The main extruder is auto-detected from the G-code; only the separator extruder is selected via --tool or an interactive prompt showing the file's filament table.
- M83 relative E, used by PrusaSlicer XL, copies E deltas verbatim; M82 absolute E, the Cura default, rebases the copied block with G92 E0 and a later G92 restore so the original absolute E stream remains valid.
- CLI options include --tool N, --stride H, --z-gap Z, --temp S, --fan S, --from-layer Z, --out OUT with default INPUT_gapfill.gcode and never overwriting INPUT, --analyze, --toolchange (T default, M600, or custom with --custom-change GCODE and a {tool} placeholder), and --dry-run.
- It is standalone Python 3.6+ stdlib only; PrusaSlicer post-processing uses python3 /path/to/multiboard_gapfill.py --tool 1 and PrusaSlicer appends the output filename as the last argument, while Cura uses the bundled MultiboardGapFill.py wrapper.
- Layer parsing anchors blocks on ;LAYER_CHANGE for PrusaSlicer or ;LAYER: for Cura, with regex constants for moves, Z, E, layer changes, bare Z, and tool T changes.

## Concepts
- G-code post-processing
- stacked print gap fill
- PrusaSlicer
- Cura
- sacrificial separator layer
- tool change
- relative and absolute extrusion
- layer plane detection
- Python stdlib

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
