---
type: FileRead
title: Read powder-coat-fusing.md laser process notes
description: P3 80W CO2 laser fusing black powder coat on 1/8" MDF
resource: agentmemory://observation/obs_mxxxg4qz_5b90fb3dbce3
tags: ["powder coat fusing", "CO2 laser engraving", "MDF substrate laser processing", "laser material test matrix", "fileread"]
timestamp: 2026-12-21T23:49:50.987230+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 5
confidence: 1
---
# Summary

Read reference documentation for fusing black powder coat on MDF using a P3 80W CO2 laser. The file provides a starting laser recipe, MDF-specific thermal considerations, a test matrix for parameter tuning, and visual criteria for judging fuse quality in raking light. This matters because MDF retains heat unlike metal, so settings must run at roughly half the power to avoid scorching the substrate.

## Facts
- File path: /Volumes/projects/Equipment/P3/notes/powder-coat-fusing.md
- Substrate: 1/8" MDF (3.175 mm), black powder-coated
- Fusing means raising the thermoset coating past its glass transition so it reflows and crosslinks, not ablating it
- Starting recipe: Fill/Engrave mode, 8% power, 700 mm/s speed, 0.06 mm line interval, 1 pass, minimal air assist, focus on top surface of coating
- Workable ranges: Power 4–14%, Speed 500–1000 mm/s, Line interval 0.05–0.10 mm, Passes 1–3
- MDF has no heat sink, chars/smudders, emits urea-formaldehyde fumes, warps with heat; ablation reads as light tan/brown fiber
- Test matrix uses 10 mm squares at 0.06 mm interval, varying power (5/8/11/14%) and speed (500/700/900 mm/s)
- Multi-pass at lower power fuses more evenly and scorches less than one hot pass

## Concepts
- powder coat fusing
- CO2 laser engraving
- MDF substrate laser processing
- laser material test matrix

## Files
- `/Volumes/projects/Equipment/P3/notes/powder-coat-fusing.md`

_Importance: 5 · Confidence: 1_
