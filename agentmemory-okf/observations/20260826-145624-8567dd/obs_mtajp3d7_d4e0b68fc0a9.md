---
type: file_edit
title: Updated OpenSCAD thread generation guidance
description: Skill doc changed to prefer importing and extending an existing STL thread
resource: agentmemory://observation/obs_mtajp3d7_d4e0b68fc0a9
tags: ["OpenSCAD", "thread generation", "STL import and union", "linear_extrude twist", "manifold mesh", "non-manifold seams", "parametric CAD", "file_edit"]
timestamp: 2026-08-26T20:27:23.077808+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 6
confidence: 1
---
# Summary

A patch updated the OpenSCAD printable skill guidance to prioritize importing and extending an existing STL when the thread standard is unknown, and to regenerate parametrically only when needed. It preserves details about helix generation and common manifold pitfalls that affect printable results.

## Facts
- Patched /Users/davec/.hermes/skills/software-development/openscad-printable/SKILL.md to replace the thread-generation section.
- New default is to import the original STL into OpenSCAD and union a new extension cylinder when matching an existing thread and pitch is unknown.
- The example uses $fn = 96, EXT = 12.7 mm, BASE_H = 19.0 + EXT, import("base_centered.stl"), and a cylinder(h = EXT, r = BOTTOM_R, center = false).
- The source STL must be centered on its true axis using (xmin+xmax)/2 and (ymin+ymax)/2 before import.
- The recipe references references/import-extend-standoff.md for the import and extend workflow.
- Regenerate from scratch only with a known thread standard such as M10, NPT, or UNC or an explicit new profile request.
- linear_extrude with twist of a single tooth polygon gives a clean manifold helix; N about 8-10 times THREAD_H is sufficient.
- Previous guidance warned that hand-built polyhedron wedges create non-manifold seams and low $fn can leave non-manifold unions even when OpenSCAD reports NoError.
- The diff also notes OpenSCAD has no int(); int is ignored and silently falls back, so use floor().

## Concepts
- OpenSCAD
- thread generation
- STL import and union
- linear_extrude twist
- manifold mesh
- non-manifold seams
- parametric CAD

## Files
- `/Users/davec/.hermes/skills/software-development/openscad-printable/SKILL.md`

_Importance: 6 · Confidence: 1_
