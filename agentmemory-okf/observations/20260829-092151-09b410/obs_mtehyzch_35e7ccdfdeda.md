---
type: Observation
title: Created 3d-printing skill for failed-print G-code resume
description: Skill creation via skill_manage in the productivity category, with advisory lint warnings.
resource: agentmemory://observation/obs_mtehyzch_35e7ccdfdeda
tags: ["3D printing G-code recovery", "PrusaSlicer layer markers", "G-code surgery", "skill_manage", "Hermes skills", "observation"]
timestamp: 2026-08-29T14:50:09.902931+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 5
confidence: 1
---
# Summary

Created a reusable productivity skill for resuming failed 3D prints at a Z offset, documenting a G-code resume script and critical PrusaSlicer marker pitfalls. The tool reported success but lint flagged missing metadata, a missing When to Use section, and a dangling references/gcode-resume.md reference. These are advisory authoring-convention findings that can be fixed with skill_manage patch or write_file.

## Facts
- skill_manage(action='create') successfully created the skill '3d-printing' in category productivity.
- Skill path: productivity/3d-printing; SKILL.md located at /Users/davec/.hermes/skills/productivity/3d-printing/SKILL.md.
- The skill covers resuming failed 3D prints at a Z height offset by slicing once, cutting G-code at the layer above the failure, and replacing startup with a minimal resume preamble that heats bed and nozzle, keeps X/Y homed, and never re-homes Z.
- Reusable tool scripts/gcode_resume.py, also kept at ~/hermes-knowledge/scripts/gcode_resume.py, runs python3 scripts/gcode_resume.py INPUT.gcode --start STARTZ [--x X --y Y] [--out OUT.gcode]; it snaps up to the next real layer boundary, requires --x and --y together to rigid-shift X/Y, preserves heating commands, and removes G28/probe/purge.
- Key pitfall: PrusaSlicer emits legacy ;LAYER:N markers and 2.9+/XL ;LAYER_CHANGE plus ;Z:<height> markers; multi-material startup can contain fake G0 Z5 or G1 Z10 moves, so layer detection must anchor to ;LAYER_CHANGE and ;Z: rather than raw Z travels.
- Other documented pitfalls: --start is a layer boundary not a free Z, and the cut must be verified by diffing the resumed file head against the original at the boundary to confirm the first ;LAYER_CHANGE/;Z:, heating block, and absence of G28/probe commands.
- Lint warnings: missing frontmatter version, author, license, and metadata.hermes.tags/related_skills; no '## When to Use' section; dangling reference to references/gcode-resume.md because that file does not exist.
- Tool hint suggests adding references or scripts with skill_manage(action='write_file', name='3d-printing', file_path='references/example.md', file_content='...').

## Concepts
- 3D printing G-code recovery
- PrusaSlicer layer markers
- G-code surgery
- skill_manage
- Hermes skills

## Files
- `productivity/3d-printing`
- `/Users/davec/.hermes/skills/productivity/3d-printing/SKILL.md`
- `scripts/gcode_resume.py`
- `references/gcode-resume.md`

_Importance: 5 · Confidence: 1_
