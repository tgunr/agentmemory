---
type: file_write
title: Write verify_printable.py script
description: Skill: openscad-printable
resource: agentmemory://observation/obs_mtae23uz_4cc071128d0a
tags: ["STL verification", "3D printing mesh validation", "trimesh", "watertight mesh", "openscad-printable", "file_write"]
timestamp: 2026-08-26T17:49:32.553548+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A Python CLI script was created to verify STL files are slicer-ready by checking manifold/watertight status and component count with trimesh. It reports dimensions and exits with an appropriate status code. The file was successfully written into the openscad-printable skill directory.

## Facts
- Wrote scripts/verify_printable.py to skill 'openscad-printable'
- Script verifies STL printability: checks watertightness, single component, and bounding box dimensions using trimesh
- Exits non-zero if mesh is not watertight or has multiple components; exit code 2 on bad usage
- Prints file, watertight status, component count, verts/faces, size in mm, and height in inches
- File written to /Users/davec/.hermes/skills/software-development/openscad-printable/scripts/verify_printable.py

## Concepts
- STL verification
- 3D printing mesh validation
- trimesh
- watertight mesh
- openscad-printable

## Files
- `scripts/verify_printable.py`
- `/Users/davec/.hermes/skills/software-development/openscad-printable/scripts/verify_printable.py`

_Importance: 5 · Confidence: 1_
