---
type: file_edit
title: Patched OpenSCAD printable skill with union/minkowski fusion guidance
description: skill_manage patch on skill 'openscad-printable' SKILL.md
resource: agentmemory://observation/obs_mtama93j_7718935d45ff
tags: ["OpenSCAD union() non-manifold seam", "minkowski() fusion with sphere", "trimesh body_count vs is_watertight", "3D printable manifold geometry", "file_edit"]
timestamp: 2026-08-26T21:39:49.517712+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

A skill_manage patch appended a new troubleshooting bullet to SKILL.md in the openscad-printable skill, explaining that OpenSCAD union() of face-touching primitives produces multiple bodies and recommending minkowski() with a small sphere as a reliable fusion method to reach body_count == 1.

## Facts
- Added guidance that union() of primitives touching only at a face remains separate components; trimesh reports body_count > 1 even when is_watertight == True
- Recommended fix: fuse pieces with minkowski() + tiny sphere (r=0.15, $fn=16) to grow faces 0.15 mm so touching faces overlap into one solid
- Minkowski render is slow (~50 s) and adds face count, but reliably achieves body_count == 1; the +0.15 mm skin is invisible at print scale
- Warned against over-penetrating pieces to fix separation, as it causes self-intersections and huge genus numbers
- Patch succeeded: 1 replacement in SKILL.md for skill 'openscad-printable'

## Concepts
- OpenSCAD union() non-manifold seam
- minkowski() fusion with sphere
- trimesh body_count vs is_watertight
- 3D printable manifold geometry

## Files
- `SKILL.md (skill: openscad-printable)`

_Importance: 5 · Confidence: 1_
