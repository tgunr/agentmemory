---
type: Search
title: Viewed 3d-printing skill for print recovery
description: skill_view tool invocation for name "3d-printing"
resource: agentmemory://observation/obs_mupii4z5_874eecce1062
tags: ["3D printing print recovery", "G-code surgery", "PrusaSlicer layer markers", "gcode_resume.py", "search"]
timestamp: 2026-10-01T12:30:13.935453+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The agent retrieved the "3d-printing" skill, which documents G-code surgery for resuming failed prints at a Z height offset without re-leveling or re-homing Z. It references scripts/gcode_resume.py for automated layer cutting and resume-preamble generation, and warns about PrusaSlicer's dual layer-marker formats and multi-material XL fake Z moves that can corrupt resume output if not inspected against the real file first.

## Facts
- Skill name: 3d-printing; description: Use when resuming a failed 3D print at a Z height offset.
- Tags: 3d-printing, prusa-slicer, gcode, print-recovery; related skill: vectric-cam.
- Author: hermes-curator; version: 1; license: MIT.
- Reusable tool: scripts/gcode_resume.py (also at ~/hermes-knowledge/scripts/gcode_resume.py).
- CLI: python3 scripts/gcode_resume.py INPUT.gcode --start STARTZ [--x X --y Y] [--out OUT.gcode]; --start snaps up to next real layer boundary; --x/--y rigid-shift X/Y only, Z untouched.
- Pitfall: PrusaSlicer emits two layer-marker formats — legacy ;LAYER:N versus 2.9+/XL ;LAYER_CHANGE + ;Z: — and naive detectors can mistake startup clearance moves (G0 Z5 / G1 Z10) for layer starts.
- Homed-machine assumption: resume header must NOT emit G28 or probe commands; keep heating + safe Z lift only.
- Reference doc: references/gcode-resume.md covers marker formats and gotchas.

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
