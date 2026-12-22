---
type: FileRead
title: Viewed gcode-stacked-prints skill reference notes
description: references/stacked-gap-notes.md — stacked-gap fill technique for Prusa XL gcode
resource: agentmemory://observation/obs_mupk7cge_d0663c8934a5
tags: ["gcode stacked prints", "3D printing gap fill / separator layer", "PrusaSlicer / Prusa XL gcode analysis", "toolchange and extruder table", "fileread"]
timestamp: 2026-10-01T13:17:49.644358+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

The skill_view tool read the stacked-gap-notes.md reference file, which documents a gap-fill technique for 3D printed stacked objects on a Prusa XL. The notes analyze a real Multiboard XL gcode file where a missing layer at Z=6.4 causes two objects to fuse, and describe inserting a separator layer copied from the top layer of the lower object using a different extruder tool. Verification numbers and implementation limitations are included.

## Facts
- Skill name: gcode-stacked-prints; file: references/stacked-gap-notes.md
- Source file is 1.23 MB, 48,435 lines, PrusaSlicer 2.9.6 for Prusa XL 5T
- 62 LAYER_CHANGE blocks at Z=0.20 to 12.60 step 0.2, except missing Z=6.40
- Lower object layers 0-30 (top 6.2), upper object layers 31-61 (6.6-12.6), identical bbox [180-212]x[54-86]
- Original boundary seam has zero travel/retract between objects, causing fusion
- Extruder table: T4 is Generic PETG @XL 0.6 at 240°C, marked as used
- Inserted separator block at Z=6.4 copies donor layer Z=6.2 with tool T1, 420 lines added
- Verification: donor layer Z=6.2 has 151 extruding moves, dE 19.98; fill layer matches exactly
- Limitations: one plane per run, relative-E files only, donor must be real top-solid layer

## Concepts
- gcode stacked prints
- 3D printing gap fill / separator layer
- PrusaSlicer / Prusa XL gcode analysis
- toolchange and extruder table

## Files
- `references/stacked-gap-notes.md`

_Importance: 3 · Confidence: 1_
