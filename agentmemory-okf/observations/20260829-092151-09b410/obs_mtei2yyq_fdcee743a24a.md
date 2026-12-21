---
type: file_write
title: Created gcode-resume skill documentation
description: Wrote SKILL.md for resuming failed 3D prints from G-code at a given Z height
resource: agentmemory://observation/obs_mtei2yyq_fdcee743a24a
tags: ["G-code resume / 3D print recovery", "PrusaSlicer layer markers (;LAYER_CHANGE, ;Z:, ;LAYER:)", "Z-height layer snapping", "file_write"]
timestamp: 2026-08-29T14:53:16.030150+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 5
confidence: 1
---
# Summary

Created skill documentation for a gcode-resume workflow that lets users restart a failed 3D print from G-code above a specific Z height without replaying startup, bed leveling, or probing. The document details the external Python script usage, layer detection logic for PrusaSlicer XL and older versions, rigid X/Y shifting, and safety gotchas such as never emitting G28 in a resume file.

## Facts
- Wrote /Users/davec/hermes-knowledge/skills/gcode-resume/SKILL.md (3774 bytes)
- Document covers resuming PrusaSlicer/Prusa XL prints above a failed layer using an external Python script
- Script path: /Users/davec/hermes-knowledge/scripts/gcode_resume.py
- Layers at/under --start are cut; printing resumes at first layer Z > --start (layer snap, not free height)
- Handles three layer-marker formats: PrusaSlicer XL ;LAYER_CHANGE/;Z:, older ;LAYER:, and fallback G0/G1 Z travel
- Forces M82 absolute extrusion, preserves heating commands, omits G28/G29 startup/probing
- Example verified on a real 1,022,138-line Prusa XL file, resuming at Z=0.98 after --start 0.87

## Concepts
- G-code resume / 3D print recovery
- PrusaSlicer layer markers (;LAYER_CHANGE, ;Z:, ;LAYER:)
- Z-height layer snapping

## Files
- `/Users/davec/hermes-knowledge/skills/gcode-resume/SKILL.md`

_Importance: 5 · Confidence: 1_
