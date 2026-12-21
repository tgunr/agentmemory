---
type: file_write
title: Created openscad-printable skill for STL/OpenSCAD workflow
description: Skill creation under software-development/openscad-printable with lint warnings for missing metadata and dangling references
resource: agentmemory://observation/obs_mtae1pfi_0567a4fbec94
tags: ["OpenSCAD", "STL reverse-engineering", "trimesh watertight verification", "parametric CAD", "threaded standoff helix via linear_extrude twist", "OpenSCAD int() gotcha", "mesh decimation / fast_simplification", "3D printing manifold checks", "file_write"]
timestamp: 2026-08-26T17:49:13.852165+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 6
confidence: 1
---
# Summary

The agent created the openscad-printable skill to capture a reusable workflow for measuring STLs with trimesh and generating parametric, verifiable printable OpenSCAD parts with reliable threaded geometry. The creation succeeded but emitted advisory lint warnings about missing frontmatter metadata and two dangling references to template/reference files that must be added separately. The documented gotchas (no int() in OpenSCAD, mesh decimation breaking watertightness, manifold verification requirements) make the skill non-trivial to reconstruct from scratch.

## Facts
- Created skill 'openscad-printable' v1.0.0, author hermes-curator, license MIT, category software-development, at /Users/davec/.hermes/skills/software-development/openscad-printable/SKILL.md
- Skill purpose: reverse-engineer STL or generate printable OpenSCAD parts; explicitly NOT for editing Gridfinity forks on a Samba mount (that belongs to openscad-cad), though watertight/thread techniques overlap
- Workflow: measure source STL(s) with trimesh (handles binary and ASCII; attachment STLs are usually binary), build parametric .scad with named constants including an EXT size tweak, echo key dims to stderr, render headless with openscad -o out.stl model.scad requiring Status: NoError and no ERROR/Parser error, verify with trimesh is_watertight==True and single component via len(m.split(only_watertight=False))==1, report height in mm and inches (÷25.4), deliver both .stl and .scad and copy into a real workspace dir not /tmp
- Thread generation: linear_extrude(height=THREAD_H, twist=360*(THREAD_H/PITCH), slices=N) of a single tooth polygon; N ≈ 8–10 × THREAD_H; keep $fn at 96 so thread-core cylinder + helix + body union is manifold; hand-built polyhedron helix wedges create non-manifold seams and are not worth it
- Pitfalls: OpenSCAD has no int() — slices = int(x) emits WARNING: Ignoring unknown function 'int' and silently falls back to a wrong value while still rendering; use floor() or a literal/computed number
- Pitfall: do not decimate a watertight mesh to shrink it for the slicer — fast_simplification broke watertightness here, turning one clean part into 61 components; a ~100k-face STL slices fine in PrusaSlicer so leave it
- Pitfall: verify printable parts with watertight + single-component, not the facet-count/vertex-set diff used by openscad-cad for cut no-ops, since that only checks whether a cut bit and does not prove manifoldness
- Length conversion: 1/4" = 6.35 mm, 1/2" = 12.7 mm; when user says at least 1/4 to 1/2 inch, default to the max 12.7 mm for margin and show both units
- Lint warnings: missing metadata.hermes.{tags, related_skills}; dangling references to references/stl-measurement.md and templates/threaded_standoff.scad; skill_manage hint says use action='write_file' with file_path/​file_content to add them

## Concepts
- OpenSCAD
- STL reverse-engineering
- trimesh watertight verification
- parametric CAD
- threaded standoff helix via linear_extrude twist
- OpenSCAD int() gotcha
- mesh decimation / fast_simplification
- 3D printing manifold checks

## Files
- `/Users/davec/.hermes/skills/software-development/openscad-printable/SKILL.md`

_Importance: 6 · Confidence: 1_
