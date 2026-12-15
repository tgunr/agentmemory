---
type: file_write
title: Create documentation for gcode-stacked-prints
description: Writing SKILL.md for the gap separator tool
resource: agentmemory://observation/obs_mupiv3co_556da9a8e7b6
tags: ["G-code manipulation", "stacked-print air gaps", "relative extrusion (M83)", "sacrificial separator layer", "multiboard", "file_write"]
timestamp: 2026-10-01T12:40:18.356610+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Created a comprehensive documentation file (SKILL.md) explaining the problem of vertical object stacking in PrusaSlicer and the technical solution provided by the gap-insertion scripts. The document outlines the technical workflow, G-code syntax requirements (M83, toolchanges, Z-anchors), and usage instructions.

## Facts
- Tool purpose: Fills air gaps in stacked-print G-code with a sacrificial separator layer.
- Core script: `scripts/insert_gap_layer.py` identifies gaps by detecting jumps in the `;Z:` sequence.
- Analysis tool: `scripts/stack_analyze.py` provides dE/moves tables for gap verification.
- Compatibility: Requires PrusaSlicer 2.9.x/Prusa XL multi-tool files using relative extrusion (M83).
- Safety: Non-destructive output (`INPUT_gapfill.gcode`), refuses M82 absolute extrusion, and detects existing fills.

## Concepts
- G-code manipulation
- stacked-print air gaps
- relative extrusion (M83)
- sacrificial separator layer
- multiboard

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md`

_Importance: 5 · Confidence: 1_
