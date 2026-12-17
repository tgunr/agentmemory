---
type: discovery
title: Skill Discovery: 3D Printing
description: Information on print recovery, fit clearance, and slicer tuning
resource: agentmemory://observation/obs_mwjig1hi_c77d1f0d23e5
tags: ["G-code recovery", "fit clearance", "slicer tuning", "PrusaSlicer layer markers", "3D printing", "G-code surgery", "discovery"]
timestamp: 2026-11-16T17:01:23.705742+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 5
confidence: 1
---
# Summary

The user queried the '3d-printing' skill to understand how to handle print failures and part tolerances. The skill provides specific technical instructions for G-code surgery and warns of critical pitfalls regarding PrusaSlicer marker formats.

## Facts
- Skill covers three main areas: G-code recovery, Fit & clearance, and Measuring a model.
- G-code recovery is handled via `scripts/gcode_resume.py`.
- PrusaSlicer uses two different layer-marker formats: Legacy (`;LAYER:N`) and 2.9+/XL (`;LAYER_CHANGE` + `;Z:|`).
- Recovery requires a minimal resume preamble: heating without re-homing Z to avoid colliding with the existing print.
- The script `scripts/gcode_resume.py` supports `--start STARTZ` and rigid-shifting with `--x` and `--y`.

## Concepts
- G-code recovery
- fit clearance
- slicer tuning
- PrusaSlicer layer markers
- 3D printing
- G-code surgery

## Files
- `scripts/gcode_resume.py`
- `~/hermes-knowledge/scripts/gcode_resume.py`
- `references/gcode-resume.md`

_Importance: 5 · Confidence: 1_
