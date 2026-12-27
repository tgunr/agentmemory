---
type: discovery
title: Viewed 3d-printing skill for failed print resume
description: skill_view tool returned skill content and usage details
resource: agentmemory://observation/obs_mupiidnw_32a687e9ce5d
tags: ["3D printing print recovery", "G-code surgery", "PrusaSlicer layer markers", "gcode_resume.py", "discovery"]
timestamp: 2026-10-01T12:30:25.193578+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The agent invoked skill_view for the "3d-printing" skill, which returned documentation for resuming a failed print at a Z height offset using G-code surgery. The skill centers on scripts/gcode_resume.py, which cuts a G-code file at the layer above the failure, strips startup/homing/probe commands, preserves heating, and snaps up to the next real layer boundary. A key warning is that PrusaSlicer uses two different layer-marker formats, and startup clearance moves (e.g., G0 Z5) can be misdetected as the first layer, so real files must be inspected before trusting output.

## Facts
- Skill name: 3d-printing
- Description: Use when resuming a failed 3D print at a Z height offset
- Tags: 3d-printing, prusa-slicer, gcode, print-recovery
- Related skills: vectric-cam
- Reusable tool: scripts/gcode_resume.py (also at ~/hermes-knowledge/scripts/gcode_resume.py)
- CLI: python3 scripts/gcode_resume.py INPUT.gcode --start STARTZ [--x X --y Y] [--out OUT.gcode]
- PrusaSlicer emits two layer-marker formats: legacy ;LAYER:N and 2.9+/XL ;LAYER_CHANGE plus ;Z:
- Startup may contain fake Z moves like G0 Z5 / G1 Z10 that must not be mistaken for layer boundaries
- Resume header must not emit G28 or probe commands; machine assumed already homed with failed part on bed
- Reference doc: references/gcode-resume.md covers marker formats and gotchas

## Concepts
- 3D printing print recovery
- G-code surgery
- PrusaSlicer layer markers
- gcode_resume.py

## Files
- `scripts/gcode_resume.py`
- `references/gcode-resume.md`
- `~/hermes-knowledge/scripts/gcode_resume.py`

_Importance: 5 · Confidence: 1_
