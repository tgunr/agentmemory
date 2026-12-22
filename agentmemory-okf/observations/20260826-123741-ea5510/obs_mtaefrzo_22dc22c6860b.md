---
type: file_edit
title: Added STL reverse-engineering guide to OpenSCAD skill docs
description: Patch applied to SKILL.md adding mesh measurement and OpenSCAD regeneration workflow
resource: agentmemory://observation/obs_mtaefrzo_22dc22c6860b
tags: ["STL reverse engineering", "OpenSCAD helical thread generation", "trimesh numpy mesh measurement", "watertight STL verification", "file_edit"]
timestamp: 2026-08-26T18:00:10.353547+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 6
confidence: 1
---
# Summary

A patch inserted a comprehensive "Reverse-engineering an existing STL into a parametric replacement" section into the OpenSCAD CAD skill documentation. It details a verified workflow for measuring binary STL meshes with trimesh/numpy and regenerating watertight parametric OpenSCAD models, including thread geometry pitfalls and verification steps.

## Facts
- File modified: /Users/davec/.hermes/skills/software-development/openscad-cad/SKILL.md
- Added section covers loading/measuring binary STLs with trimesh+numpy, using XY bbox center as true cylinder axis, percentile-based radial profile splitting, thread crest vs body OD distinction, female thread detection, and unreliable pitch estimation
- OpenSCAD watertight recipe: linear_extrude with twist for helical thread tooth polygon, avoid rotate_extrude+polyhedron ridge (NotManifold error), int() is invalid use integer literals, keep $fn 72-120, do not decimate with trimesh.simplify
- Session example: body OD 34.29mm (r=17.146) vs thread major 20.89mm (r=10.445); using wrong radius produced undersized thread
- Deliver both .scad and .stl, verify delivered STL is watertight single component with matching radial profile in same world coordinate frame as source

## Concepts
- STL reverse engineering
- OpenSCAD helical thread generation
- trimesh numpy mesh measurement
- watertight STL verification

## Files
- `/Users/davec/.hermes/skills/software-development/openscad-cad/SKILL.md`

_Importance: 6 · Confidence: 1_
