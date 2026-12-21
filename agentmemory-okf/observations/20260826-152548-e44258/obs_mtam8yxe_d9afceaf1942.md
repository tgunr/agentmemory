---
type: discovery
title: Viewed openscad-printable skill definition
description: Skill lookup for STL reverse-engineering and printable OpenSCAD part generation
resource: agentmemory://observation/obs_mtam8yxe_d9afceaf1942
tags: ["OpenSCAD parametric modeling", "STL reverse-engineering", "trimesh mesh verification", "watertight manifold check", "discovery"]
timestamp: 2026-08-26T21:38:49.677086+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

The agent retrieved the openscad-printable skill definition, which documents how to reverse-engineer STLs and generate printable parametric OpenSCAD parts. It covers a five-step workflow using trimesh for measurement, headless OpenSCAD rendering, watertight verification, and dual delivery of .stl and .scad files, plus thread generation guidance and OpenSCAD-specific pitfalls like the missing int() function.

## Facts
- Skill name: openscad-printable (version 1.0.0, author hermes-curator, MIT license)
- Description: Reverse-engineer STL or generate printable OpenSCAD parts
- Tags: openscad, stl, 3d-printing, cad, parametric, reverse-engineering, trimesh
- Related skill: openscad-cad
- Workflow: measure STL with trimesh → build parametric .scad → render headless (openscad -o out.stl model.scad) → verify watertight single component → deliver both .stl and .scad
- Verification requires trimesh is_watertight == True and len(m.split(only_watertight=False)) == 1; report height in mm and inches
- Thread technique: import original STL + union with extension cylinder preserves thread geometry without pitch guessing
- Pitfall: OpenSCAD has no int(); use floor() instead to avoid silent wrong values
- Referenced docs: references/stl-measurement.md, scripts/verify_printable.py, references/import-extend-standoff.md

## Concepts
- OpenSCAD parametric modeling
- STL reverse-engineering
- trimesh mesh verification
- watertight manifold check

## Files
- `references/stl-measurement.md`
- `scripts/verify_printable.py`
- `references/import-extend-standoff.md`

_Importance: 5 · Confidence: 1_
