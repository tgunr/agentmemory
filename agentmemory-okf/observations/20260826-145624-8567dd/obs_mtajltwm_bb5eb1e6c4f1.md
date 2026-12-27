---
type: discovery
title: Viewed openscad-printable skill definition
description: skill_view for openscad-printable v1.0.0 by hermes-curator
resource: agentmemory://observation/obs_mtajltwm_bb5eb1e6c4f1
tags: ["OpenSCAD parametric modeling", "STL reverse-engineering", "trimesh watertight verification", "linear_extrude twist helix thread generation", "OpenSCAD int() pitfall", "discovery"]
timestamp: 2026-08-26T20:24:50.851704+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 3
confidence: 1
---
# Summary

The agent viewed the openscad-printable skill definition, which documents a workflow for reverse-engineering STLs and generating printable parametric OpenSCAD parts. The skill covers STL measurement with trimesh, headless OpenSCAD rendering, watertight verification, reliable thread generation via linear_extrude twist, and key pitfalls such as OpenSCAD lacking int() and mesh decimation breaking manifoldness. This establishes the standard procedure for delivering printable .stl and .scad pairs.

## Facts
- Skill name: openscad-printable, version 1.0.0, author hermes-curator, license MIT
- Description: Reverse-engineer STL or generate printable OpenSCAD parts
- Tags: openscad, stl, 3d-printing, cad, parametric, reverse-engineering, trimesh
- Related skill: openscad-cad, distinct workflow for Gridfinity forks on Samba mount
- Workflow: measure STL with trimesh, build parametric .scad with named constants, render headless with openscad -o out.stl model.scad, verify watertight and single component with trimesh, deliver both .stl and .scad
- Thread generation: linear_extrude with twist=360*(THREAD_H/PITCH) of single tooth polygon, N ≈ 8-10 × THREAD_H slices, $fn ≥ 96 for manifold seams
- Pitfall: OpenSCAD has no int(); use floor() instead to avoid silent wrong values
- Pitfall: Do not decimate watertight mesh; fast_simplification broke watertightness into 61 components
- Unit conversion: 1/4 inch = 6.35 mm, 1/2 inch = 12.7 mm
- Printable verification requires is_watertight == True and len(m.split(only_watertight=False)) == 1

## Concepts
- OpenSCAD parametric modeling
- STL reverse-engineering
- trimesh watertight verification
- linear_extrude twist helix thread generation
- OpenSCAD int() pitfall

## Files
- `references/stl-measurement.md`
- `scripts/verify_printable.py`
- `templates/threaded_standoff.scad`

_Importance: 3 · Confidence: 1_
