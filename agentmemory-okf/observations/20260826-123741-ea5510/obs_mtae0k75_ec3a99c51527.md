---
type: Error
title: Skill creation rejected — description exceeds 60-char budget
description: skill_manage create for openscad-printable failed on YAML description length
resource: agentmemory://observation/obs_mtae0k75_ec3a99c51527
tags: ["skill management", "OpenSCAD", "STL reverse-engineering", "3D printing", "watertight mesh verification", "parametric CAD", "trimesh", "error"]
timestamp: 2026-08-26T17:48:20.414361+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

Attempted to register the openscad-printable skill for OpenSCAD 3D-printable part generation and STL reverse-engineering, but skill_manage rejected it because the frontmatter description was 216 characters, far over the 60-character system-prompt budget. The error requires a one-sentence description starting with the trigger and ending with a period, with all operational detail relocated into the skill body so the skill index routing signal is preserved.

## Facts
- Tool: skill_manage, action: create, category: software-development
- Skill name: openscad-printable, version 1.0.0, author: hermes-curable, license: MIT
- YAML description was 216 characters; new skills require ≤60 chars: one sentence, trigger first, ends with a period
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying the routing signal
- Required fix: move detail into the skill body, keep description as a single short routing sentence
- Skill covers trimesh STL measurement, parametric .scad builds, headless openscad render, watertight/single-component verification, linear_extrude twist thread generation
- Documented pitfalls: OpenSCAD has no int() (use floor()), do not decimate watertight meshes, verify one component, convert inches to mm (1/4" = 6.35 mm, 1/2" = 12.7 mm)

## Concepts
- skill management
- OpenSCAD
- STL reverse-engineering
- 3D printing
- watertight mesh verification
- parametric CAD
- trimesh

## Files
- `references/stl-measurement.md`
- `scripts/verify_printable.py`
- `templates/threaded_standoff.scad`

_Importance: 4 · Confidence: 1_
