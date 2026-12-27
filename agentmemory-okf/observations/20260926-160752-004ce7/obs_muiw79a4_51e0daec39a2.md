---
type: FileRead
title: OpenSCAD CAD skill: Samba mount editing & verification workflow
description: Loaded skill covering parametric CAD editing on TCC-blocked Samba mounts
resource: agentmemory://observation/obs_muiw79a4_51e0daec39a2
tags: ["OpenSCAD", "Samba mount TCC-blocked writes", "rsync over SSH", "headless rendering", "parametric CAD", "STL reverse-engineering", "trimesh numpy measurement", "fileread"]
timestamp: 2026-09-26T21:19:17.687687+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 5
confidence: 1
---
# Summary

Loaded the openscad-cad skill detailing the workflow for editing and verifying OpenSCAD projects on a Samba mount. The agent must author locally in /tmp and push via SSH/rsync because direct writes to /Volumes are TCC-blocked, compile-verify with native headless OpenSCAD, and revert on the native filesystem. Also documents STL reverse-engineering measurement techniques using trimesh and numpy.

## Facts
- Skill name: openscad-cad, version 1.0.0, author hermes-curator, related skill samba-mount-access
- Agent cannot write /Volumes/* directly (TCC-blocked); reads are fine
- Author changes locally in /tmp (APFS), push via rsync over SSH to pve.local native fs at /home/projects/<path>
- Compile-verify on Mac with native headless OpenSCAD: openscad -o /tmp/out.stl /Volumes/projects/.../entry.scad
- File-local parameter assignment shadows -D flag; edit value in file with patch, not -D
- Revert on native fs via SSH git checkout, never on /Volumes mount
- STL reverse-engineering uses trimesh+numpy; vertices often in absolute world coords
- True axis of cylindrical part = XY bounding-box center, not vertex centroid
- Radial profile: outer = percentile(r,92), inner = percentile(r,8) per Z slice
- Body OD differs from thread crest diameter; measure thread crest separately

## Concepts
- OpenSCAD
- Samba mount TCC-blocked writes
- rsync over SSH
- headless rendering
- parametric CAD
- STL reverse-engineering
- trimesh numpy measurement

## Files
- `/Volumes/*`
- `/tmp`
- `/home/projects/<path>`

_Importance: 5 · Confidence: 1_
