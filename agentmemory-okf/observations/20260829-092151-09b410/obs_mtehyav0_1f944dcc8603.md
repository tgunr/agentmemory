---
type: Error
title: Failed to create 3d-printing skill: description exceeds 60-char limit
description: Skill creation for print recovery and G-code surgery rejected by skill_manage validation
resource: agentmemory://observation/obs_mtehyav0_1f944dcc8603
tags: ["skill description length constraint", "skill index truncation and routing signal", "3D printing print recovery", "G-code surgery and layer-boundary resume", "PrusaSlicer layer marker formats", "error"]
timestamp: 2026-08-29T14:49:38.167081+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 3
confidence: 1
---
# Summary

A request was made to create a 3d-printing skill for print recovery and G-code editing, but validation failed because the description was 110 characters long. The skill index truncates descriptions to 57 characters plus an ellipsis, so the description must be shortened to one trigger-first sentence while detailed instructions stay in the skill body.

## Facts
- Attempted skill_manage create with category productivity and name 3d-printing
- The description was 110 characters, exceeding the 60-character system-prompt budget for new skills
- New skill descriptions must be a single sentence, with the trigger first, ending with a period
- The skill index truncates longer descriptions to 57 characters plus '...', which destroys the routing signal
- Guidance: move detail into the skill body rather than the description
- The skill content itself was valid and covers resuming a failed print above the failure Z with a minimal preamble, never re-homing Z, and a reusable scripts/gcode_resume.py tool

## Concepts
- skill description length constraint
- skill index truncation and routing signal
- 3D printing print recovery
- G-code surgery and layer-boundary resume
- PrusaSlicer layer marker formats

## Files
- `scripts/gcode_resume.py`
- `~/hermes-knowledge/scripts/gcode_resume.py`
- `references/gcode-resume.md`

_Importance: 3 · Confidence: 1_
