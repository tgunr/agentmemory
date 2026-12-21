---
type: Observation
title: OpenSCAD printable skill creation blocked by 66-char description
description: skill_manage create for openscad-printable rejected: description exceeds 60-char system-prompt budget
resource: agentmemory://observation/obs_mtae11wh_66624e8dcf4e
tags: ["skill_manage create", "skill description length limit", "OpenSCAD parametric modeling", "STL reverse-engineering with trimesh", "watertight mesh verification", "threaded standoff generation", "3D printing slicer workflow", "observation"]
timestamp: 2026-08-26T17:48:43.358678+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

A new OpenSCAD printable-part skill was created in intent but the tool rejected it because its description was 66 characters, exceeding the 60-char system-prompt budget. The fix is to rewrite the description as one short trigger-first sentence ending in a period and move all workflow detail into the skill body. The full technical guidance remains recoverable from the submitted content.

## Facts
- skill_manage create was attempted for category software-development with skill name openscad-printable, version 1.0.0, author hermes-curator, license MIT, tags openscad/stl/3d-printing/cad/parametric/reverse-engineering/trimesh, related_skills openscad-cad.
- Creation failed with error: "Description is 66 chars — new skills must fit the 60-char system-prompt budget (one sentence, trigger first, ends with a period). The skill index truncates longer descriptions to 57 chars + '...', destroying the routing signal. Move detail into the skill body."
- Skill body content was intact and detailed: workflow of measuring STL with trimesh, writing parametric .scad with named constants and an EXT tweak, rendering with openscad -o out.stl model.scad requiring Status: NoError, verifying watertight + single component with trimesh, delivering both .stl and .scad.
- Documented thread generation via linear_extrude with twist=360*(THREAD_H/PITCH) and slices=N, and warned that polyhedron wedges create non-manifold seams; $fn should be high enough (96).
- Pitfalls noted: OpenSCAD has no int() so slices=int(x) silently falls back to a wrong value while still rendering (use floor()); do not decimate watertight meshes with fast_simplification as it can split one clean part into 61 components; convert inches carefully (1/4" = 6.35 mm, 1/2" = 12.7 mm) and default to the max for margin.

## Concepts
- skill_manage create
- skill description length limit
- OpenSCAD parametric modeling
- STL reverse-engineering with trimesh
- watertight mesh verification
- threaded standoff generation
- 3D printing slicer workflow

_Importance: 4 · Confidence: 1_
