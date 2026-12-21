---
type: Observation
title: Loaded 3d-printing skill: G-code resume surgery above a failed Z
description: Skill description: use when resuming a failed 3D print at a Z height offset; no bed leveling/probing/full startup on resume
resource: agentmemory://observation/obs_mtehztor_fcf2734a6618
tags: ["3D printing print recovery", "G-code surgery", "gcode_resume.py", "PrusaSlicer layer markers", "multi-material XL / LAYER_CHANGE Z marker", "Z height offset resume", "no re-homing / homed machine assumption", "absolute extrusion and G92 E0.0 per-layer reset", "observation"]
timestamp: 2026-08-29T14:50:49.223419+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 5
confidence: 1
---
# Summary

The agent loaded the "3d-printing" skill to recover a failed print at a Z offset without a full re-print or re-homing. The skill defines a G-code surgery workflow driven by scripts/gcode_resume.py, with strong warnings about PrusaSlicer layer-marker variants and fake startup Z moves that can corrupt an otherwise valid resume. These details matter because a wrong layer anchor produces a wrecked resume, so real-file verification is mandatory before running on an actual job.

## Facts
- Skill name is "3d-printing"; description: "Use when resuming a failed 3D print at a Z height offset."
- Core method: slice normally (or reuse the original .gcode), cut at the layer just above the failure, replace startup with a minimal resume preamble (heat bed+nozzle, keep X/Y homed, never re-home Z, resync extruder, drop to resume Z, print remaining layers).
- Reusable tool: scripts/gcode_resume.py (also kept by user at ~/hermes-knowledge/scripts/gcode_resume.py); usage: python3 scripts/gcode_resume.py INPUT.gcode --start STARTZ [--x X --y Y] [--out OUT.gcode].
- --start snaps UP to the next real layer boundary; layers at/under STARTZ are cut; mid-layer resume is impossible. --x/--y are mandatory together and rigid-shift all kept X/Y so the first point lands at (X,Y); Z untouched.
- Heating commands (M104/M109/M140/M190) from the dropped startup are preserved; G28 / probe / purge are removed (machine assumed already homed).
- Pitfall 1: PrusaSlicer emits two layer-marker formats — legacy ";LAYER:N" with the next G0/G1 Z move giving layer height, and 2.9+/XL multi-material ";LAYER_CHANGE" plus ";Z:<height>" (with ;HEIGHT:, ;BEFORE_LAYER_CHANGE), plus inline Z on travel moves. A detector validated only on ";LAYER:" once grabbed a G0 Z5 startup clearance move as the first layer on a real XL file.
- Pitfall 2: multi-material XL startup contains fake Z moves (G0 Z5 / G1 Z10 move-away-in-Z priming); anchor layer detection to ;LAYER_CHANGE + ;Z:, never raw Z travels.
- Pitfall 3: do not emit G28 or probe commands in the resume header — re-homing Z rams the nozzle through the part; keep only heating + safe Z lift + X/Y home (or none).
- Pitfall 4: absolute extrusion is safe because PrusaSlicer resets E per layer via G92 E0.0, so forcing M82 at the top of the resumed file suffices — no manual E resync, no blob.
- Pitfall 5: layers might be 0.2/0.4/0.6/0.8/0.98..., so "above 0.87" means resume at Z=0.98; if the failure happened during the 0.8 layer, only --start 0.8 (re-print from 0.98) is sane.
- Pitfall 6: verify the cut on the real file — diff head vs original at the boundary, confirm first ;LAYER_CHANGE/;Z: is the expected layer, heating block present, G28/probe gone; show user before/after rather than just reporting done.
- Reference doc: references/gcode-resume.md covers marker formats, real-file evidence, and gotchas.

## Concepts
- 3D printing print recovery
- G-code surgery
- gcode_resume.py
- PrusaSlicer layer markers
- multi-material XL / LAYER_CHANGE Z marker
- Z height offset resume
- no re-homing / homed machine assumption
- absolute extrusion and G92 E0.0 per-layer reset

## Files
- `scripts/gcode_resume.py`
- `~/hermes-knowledge/scripts/gcode_resume.py`
- `references/gcode-resume.md`

_Importance: 5 · Confidence: 1_
