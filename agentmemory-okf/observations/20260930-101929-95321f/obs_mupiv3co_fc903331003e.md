---
type: file_write
title: Create stacked-gap fill reference notes
description: Documentation of G-code analysis for Multiboard XL gap filling
resource: agentmemory://observation/obs_mupiv3co_fc903331003e
tags: ["G-code analysis", "stacked-gap fill", "layer insertion", "relative extrusion (M83)", "tool change management", "file_write"]
timestamp: 2026-10-01T12:40:18.356633+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 6
confidence: 1
---
# Summary

The user documented technical findings from a G-code analysis to support a "stacked-gap fill" feature. This includes the specific layer anatomy, extruder profiles, and the mechanics of inserting a separator layer to prevent object fusion.

## Facts
- Analyzed Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode (1.23 MB, PrusaSlicer 2.9.6)
- Identified a missing layer at Z=6.40 between Z=6.2 and Z=6.6
- Gap filling strategy involves inserting a donor layer (Z=6.2) shifted by +0.2mm using tool T1 (Breakaway PLA)
- Identified tool change sequences: M217 Z2 (Z hop), M83 (relative E), and M572 (pressure advance)
- Constraint: Script only supports Relative-E files (PrusaSlicer XL default)

## Concepts
- G-code analysis
- stacked-gap fill
- layer insertion
- relative extrusion (M83)
- tool change management

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/references/stacked-gap-notes.md`

_Importance: 6 · Confidence: 1_
