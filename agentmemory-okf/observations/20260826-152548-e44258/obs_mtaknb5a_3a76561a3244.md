---
type: FileRead
title: Viewed openscad-cad skill definition from SKILL.md
description: skill_view tool retrieved OpenSCAD CAD editing workflow for Samba mounts
resource: agentmemory://observation/obs_mtaknb5a_3a76561a3244
tags: ["OpenSCAD", "Samba mount", "TCC-blocked writes", "headless rendering", "STL reverse engineering", "trimesh", "parametric CAD", "fileread"]
timestamp: 2026-08-26T20:53:59.466361+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

The skill_view tool retrieved the openscad-cad skill definition from SKILL.md, documenting how to edit and verify OpenSCAD CAD files stored on Samba mounts when direct writes are TCC-blocked. The workflow requires authoring locally in /tmp, pushing changes via rsync over SSH to the native backing store, and compiling headlessly with native OpenSCAD on macOS. It also covers reverse-engineering binary STLs into parametric OpenSCAD models using trimesh and numpy, with specific guidance on distinguishing body OD from thread major diameter.

## Facts
- Skill name: openscad-cad, version 1.0.0, authored by hermes-curator, MIT license
- .scad files live on Samba mounts under /Volumes/* which are TCC-blocked for writes from the agent's SSH terminal
- Workflow: author locally in /tmp, push via rsync over SSH to native backing store (pve.local:/home/projects/), then compile-verify headlessly on Mac with native OpenSCAD
- -D OpenSCAD flags are silently shadowed by file-local parameter assignments, so parameters must be edited directly in the file
- Git operations (checkout/revert) must be performed on the native filesystem via SSH, not on /Volumes/* paths
- STL reverse-engineering uses trimesh + numpy; body OD (34.29mm) differs from thread major diameter (20.89mm), requiring separate measurement
- Cylindrical part axis should use XY bounding-box center (min+max)/2, not vertex mean/centroid

## Concepts
- OpenSCAD
- Samba mount
- TCC-blocked writes
- headless rendering
- STL reverse engineering
- trimesh
- parametric CAD

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
