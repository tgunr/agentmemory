---
type: CommandRun
title: Guarded engine reruns, clean-input verification, and Cura wrapper resync
description: Terminal validation and package test for multiboard gap-fill
resource: agentmemory://observation/obs_muploxtp_f79485035624
tags: ["Cura postprocessing", "G-code stacked prints", "rerun guard", "wrapper resync", "commandrun"]
timestamp: 2026-10-01T13:59:30.107167+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 6
confidence: 1
---
# Summary

The guarded engine now refuses double-filling on already-processed G-code while preserving byte-identical output for clean inputs. The Cura wrapper was regenerated from the guarded core engine and passed syntax and package-layout verification.

## Facts
- Rerunning gap66.gcode and r1.gcode with --tool 1 exits 1 with "input already contains multiboard-gap-fill layers - refusing to double-fill."
- Clean input regenerates r1.gcode byte-identical to input_gapfill.gcode.
- Z=6.6 plane appears exactly once with extrusion; output is 48855 lines (420 added), 63 layers (was 62).
- Cura wrapper resynced from core engine to 725 lines with valid Python syntax.
- Wrapper settings are custom_change, fan, sep_tool, stride, temp, toolchange, and z_gap.
- Package-layout execute matches verified build: True.

## Concepts
- Cura postprocessing
- G-code stacked prints
- rerun guard
- wrapper resync

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/MultiboardGapFill.py`

_Importance: 6 · Confidence: 1_
