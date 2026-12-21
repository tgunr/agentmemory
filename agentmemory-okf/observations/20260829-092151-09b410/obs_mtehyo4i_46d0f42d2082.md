---
type: Observation
title: Failed skill creation for "3d-printing" (description too long)
description: skill_manage create attempt rejected by 60-char description budget
resource: agentmemory://observation/obs_mtehyo4i_46d0f42d2082
tags: ["skill creation description length limit", "3D print recovery", "G-code surgery", "PrusaSlicer layer markers", "multi-material XL slicing", "scripted gcode resume tool", "observation"]
timestamp: 2026-08-29T14:49:55.357183+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 5
confidence: 1
---
# Summary

An attempt to create a reusable "3d-printing" skill documenting how to resume a failed print at a Z offset with minimal G-code surgery was rejected because its description exceeded the 60-character index budget. No skill was created; the substantive content must be re-submitted with a short one-sentence description and detail moved into the skill body.

## Facts
- skill_manage create for category "productivity", name "3d-printing" was rejected with success=false
- Error: description is 74 chars, but new skills must fit the 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- The skill index truncates longer descriptions to 57 chars + '...', destroying the routing signal
- Instruction: move detail into the skill body, keep description short
- The full skill content was drafted: print recovery & G-code surgery — resume a failed print at a Z height above the bed without bed leveling/probing, using scripts/gcode_resume.py and references/gcode-resume.md
- Key tool details captured: --start STARTZ snaps up to next real layer boundary; --x/--y mandatory rigid shift; G28/probe removed; M104/M109/M140/M190 heating preserved
- Pitfall recorded: PrusaSlicer legacy markers ";LAYER:N" vs 2.9+/XL multi-material ";LAYER_CHANGE" + ";Z:<height>"; fake Z moves like G0 Z5 in XL startup; G92 E0.0 per layer makes absolute extrusion safe

## Concepts
- skill creation description length limit
- 3D print recovery
- G-code surgery
- PrusaSlicer layer markers
- multi-material XL slicing
- scripted gcode resume tool

## Files
- `scripts/gcode_resume.py`
- `~/hermes-knowledge/scripts/gcode_resume.py`
- `references/gcode-resume.md`

_Importance: 5 · Confidence: 1_
