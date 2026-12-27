---
type: FileRead
title: Stacked-gap fill notes for Multiboard XL G-code
description: Reference notes loaded from the gcode-stacked-prints skill
resource: agentmemory://observation/obs_muplry5b_0635947a51a3
tags: ["G-code gap fill", "PrusaSlicer layer change", "multi-tool tool change", "relative extrusion M83", "3D printing stacked gap", "Prusa XL", "fileread"]
timestamp: 2026-10-01T14:01:50.493677+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The skill view returned detailed reference notes for filling the gap between two fused Multiboard XL objects by inserting a copied separator layer at the missing Z=6.4 plane. The notes document the exact G-code insertion sequence, tool changes, and verification metrics from a real PrusaSlicer file. This matters because it defines a reproducible recipe and its constraints for generating the separator layer.

## Facts
- Source file: Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode — 48,435 lines, 1.23 MB, PrusaSlicer 2.9.6, Prusa XL 5T; 62 ;LAYER_CHANGE blocks, planes Z=0.20 to 12.60 step 0.2, with 6.40 missing; layers 0–30 are the lower object (top 6.2) and 31–61 the upper object (6.6–12.6), identical bbox [180–212]×[54–86].
- Boundary seam: the lower layer's last bead G1 X208.807 Y75.873 E.01086 flows directly into ;LAYER_CHANGE ;Z:6.6 with zero travel/retract, which is why the two objects fuse.
- Extruder table: T0 Generic PETG 240 (first layer 240, unused), T1/T2 Breakaway PLA 230 (first 220, unused), T3 Generic PETG 240 (unused), T4 Generic PETG 240 used; only T4 is marked YES.
- Startup/toolchange: M83 relative E and G92 E0.0 inside ;BEFORE_LAYER_CHANGE each layer; T4 S1 L0 D0 picks (three times in startup), M217 Z2 toolchange hop, M572 S0.032 pressure advance, M486 S0 Multiboard_2, M73 progress lines; bed is 80 PETG / 65 PLA, bed_temperature_extruder=4, and M140 is never touched so bed stays at main profile 80 C.
- Inserted block shape: separator layer Z=6.4 copies top layer Z=6.2 with tool T1 — M104 T1 S230, T1 S1 L0 D0, M109 T1 S230, ;LAYER_CHANGE, ;Z:6.4, ;HEIGHT:0.2, donor block verbatim with Z shifted +0.2 and M73 stripped, then M104 T4 S240, T4 S1 L0 D0, M109 T4 S240; 420 lines added and the original ;LAYER_CHANGE ;Z:6.6 follows untouched.
- Verification: donor layer Z=6.2 had 151 extruding moves and dE 19.98 (lines 24660–25074); the fill layer Z=6.4 matched with identical dE/moves in an independent rescan; no stray M73/M82 found.
- Limitations: one plane per run (use --z-gap for larger gaps and repeat for stacks), relative-E files only, donor must be a real top-solid layer with extrusion, and bed temperature is not modified per separator material.

## Concepts
- G-code gap fill
- PrusaSlicer layer change
- multi-tool tool change
- relative extrusion M83
- 3D printing stacked gap
- Prusa XL

## Files
- `references/stacked-gap-notes.md`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/references/stacked-gap-notes.md`

_Importance: 5 · Confidence: 1_
