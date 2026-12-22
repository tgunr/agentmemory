---
type: FileRead
title: Viewed PrusaSlicer GUI operations skill reference
description: Skill: 3d-printing, file: references/prusaslicer-gui.md
resource: agentmemory://observation/obs_mwjigasm_c9245721da3d
tags: ["PrusaSlicer", "3D printing", "Cut tool", "per-object vs print-wide settings", "preset hygiene", "impresión 3D", "fileread"]
timestamp: 2026-11-16T17:01:35.778396+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 4
confidence: 1
---
# Summary

The agent viewed the PrusaSlicer GUI skill reference, which documents literal panel paths and numbers for cutting test coupons, distinguishes per-object from print-wide settings, and prescribes using a single shared preset for fit-tuning jobs to avoid mismatches exceeding the 0.1 mm tolerance.

## Facts
- Skill name: 3d-printing; file: references/prusaslicer-gui.md; view succeeded
- Cut tool workflow: press C, height is above bed (top 10 mm of 67 mm part = 57.0), Keep upper/lower, tick Place on cut, Perform cut then slice
- Per-object settings: scale, XY size/hole compensation; print-wide settings: extrusion width, gap fill, elephant foot compensation, layer height; flow/extrusion multiplier is filament profile
- Rule: anything changing how plastic is laid down is print-wide (both parts); only geometry edits are per object
- Preset hygiene: save combination as one preset e.g. "PETG-CF 0.6 XL — tight fit" used for both jobs to avoid mismatch larger than 0.1 mm tuning

## Concepts
- PrusaSlicer
- 3D printing
- Cut tool
- per-object vs print-wide settings
- preset hygiene
- impresión 3D

## Files
- `references/prusaslicer-gui.md`

_Importance: 4 · Confidence: 1_
