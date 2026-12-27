---
type: FileRead
title: Read gap-fill donor-layer and tool-change logic in multiboard_gapfill.py
description: Lines 548-597 of the G-code stacked-print gap-fill helper script (696 lines total)
resource: agentmemory://observation/obs_mupr3x73_ecb7a77347a5
tags: ["G-code tool change", "multi-extruder gap fill", "donor layer selection", "relative vs absolute extrusion mode", "G92 re-anchoring", "fileread"]
timestamp: 2026-10-01T16:31:07.213402+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 2
confidence: 1
---
# Summary

The read uncovered the core gap-fill insertion logic: it computes a shifted separator-layer Z, validates the donor layer's extrusion data and tool identity, and prepares a tool-change insertion. This matters because correctness depends on matching donor/fill Z offsets and using a distinct extruder, and errors here would corrupt multi-extruder G-code.

## Facts
- Script computes fill height z_fill = round(g['sep_in'] + n_below * med, 3), where n_below counts shift planes strictly below g['sep_in'] - 1e-6, so cumulative stride shifts push the separator layer below the original gap.
- Donor source block is selected by matching block['z'] to z_src (opts.from_layer if set, else g['donor']) within 1e-3; insertion point is src['end'].
- Raises FillError if no layer block exists at donor Z, if multiple blocks share that Z (ambiguous donor, instructs passing --from-layer), or if src['de'] <= 0.5 (donor has no extrusion).
- Resolves main extruder via active_tool(lines, insert_at), defaulting to T0 with a log note if no T command found; requires sep_tool to differ from main_tool, otherwise FillError.
- Detects relative/absolute extrusion mode via mode_before(lines, insert_at); temp is opts.temp or default_temp_for(cfg, sep_tool), and main_temp comes from default_temp_for(cfg, main_tool); build_insert then stores the insertion and dz = z_fill - z_src.
- Logging records donor layer Z/line/moves/dE/extrusion types, fill layer Z, shift dz, relative-vs-absolute mode (verbatim vs G92 re-anchored for absolute), and the T main -> T sep tool change with temperature and return to T main.

## Concepts
- G-code tool change
- multi-extruder gap fill
- donor layer selection
- relative vs absolute extrusion mode
- G92 re-anchoring

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 2 · Confidence: 1_
