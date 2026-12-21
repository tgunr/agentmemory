---
type: CommandRun
title: Multiboard gapfill G-code processing tests
description: Ran multiboard_gapfill.py on real and synthetic M82 G-code with stride/gap detection
resource: agentmemory://observation/obs_mupk1t8c_4c551c62d8ab
tags: ["G-code gap filling", "multiboard stacked prints", "absolute E extrusion rebasing", "stride-based gap detection", "commandrun"]
timestamp: 2026-10-01T13:13:31.448105+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Executed a terminal workflow that generates a gapped synthetic G-code file and runs the multiboard_gapfill.py script against a real file and two synthetics. All three runs produced output files (r1.gcode, d.gcode, d2.gcode) with gap filling via donor-layer extrusion, shifted fill layers, absolute E rebasing, and temporary tool changes. R1 verified byte-identical to a previously validated build.

## Facts
- Script: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Generated synth_gapped.gcode with 93 layers (gapped M82 absolute-E synthetic)
- R1: real input.gcode --tool 1, assembled 48855 lines (420 added), 63 layers (was 62), byte-identical to verified build
- D: gapless synth_abs.gcode --tool 1 --stride 6.6, detected gaps at 6.6 and 13, filled at Z=6.4 (+0.2) and Z=13 (+0.4), 760 lines (279 added), 97 layers (was 95)
- D2: gapped synth_gapped.gcode --tool 1 --stride 6.6, stride ignored (real gaps found), filled at Z=6.8 (+0.2) and Z=13.4 (+0.2), 588 lines (24 added), 95 layers (was 93)
- Fill layers use absolute E rebased with G92 wrapping, tool change T0->T1->T0 inserted
- Command flagged by security scan for mass file deletion (rm -f r1.gcode d.gcode d2.gcode) and auto-approved

## Concepts
- G-code gap filling
- multiboard stacked prints
- absolute E extrusion rebasing
- stride-based gap detection

## Files
- `/tmp/multiboard/synth_gapped.gcode`
- `/tmp/multiboard/r1.gcode`
- `/tmp/multiboard/d.gcode`
- `/tmp/multiboard/d2.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
