---
type: discovery
title: OpenSCAD printable skill definition retrieved
description: skill_view for openscad-printable v1.0.0
resource: agentmemory://observation/obs_mupof1hx_aa09e262369c
tags: ["OpenSCAD parametric modeling", "STL reverse-engineering", "trimesh", "watertight mesh verification", "3D printing", "discovery"]
timestamp: 2026-10-01T15:15:47.152492+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full definition of openscad-printable, which covers reverse-engineering STLs and generating printable parametric OpenSCAD parts. It specifies a five-step workflow from trimesh measurement through watertight verification to delivering both .stl and .scad files. Key pitfalls include OpenSCAD's missing int() function and the recommendation to import-extend existing threads rather than parametrically regenerate them.

## Facts
- Skill: openscad-printable v1.0.0 by hermes-curator, MIT license
- Tags: openscad, stl, 3d-printing, cad, parametric, reverse-engineering, trimesh
- Related skill: openscad-cad
- Workflow uses trimesh for STL measurement, headless openscad rendering, and watertight/single-component verification
- OpenSCAD has no int(); use floor() instead as int() silently falls back to a wrong value
- Thread generation prefers import + extend of original STL; linear_extrude with twist for new threads

## Concepts
- OpenSCAD parametric modeling
- STL reverse-engineering
- trimesh
- watertight mesh verification
- 3D printing

## Files
- `references/stl-measurement.md`
- `scripts/verify_printable.py`
- `references/import-extend-standoff.md`

_Importance: 5 · Confidence: 1_
