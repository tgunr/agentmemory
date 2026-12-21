---
type: Observation
title: OpenSCAD CAD editing & verification skill loaded
description: Skill openscad-cad v1.0.0 loaded for editing/verifying OpenSCAD on a Samba mount
resource: agentmemory://observation/obs_mtajltwj_f29b2e9289fa
tags: ["OpenSCAD", "parametric CAD", "Gridfinity", "Samba mount", "TCC sandbox / file permissions", "rsync over SSH", "OpenSCAD headless verification", "STL reverse engineering", "observation"]
timestamp: 2026-08-26T20:24:50.848429+00:00
source: agentmemory
session_id: 20260826_145624_8567dd
importance: 6
confidence: 1
---
# Summary

The openscad-cad skill was loaded to guide editing and verifying OpenSCAD geometry on a Samba mount where the agent's SSH terminal cannot write directly. It documents a /tmp-author-rsync-push workflow, a key -D shadowing pitfall, safe git revert via native fs, and a trimesh-based method for reverse-engineering binary STLs into parametric models. These details matter because silent no-ops and wrong axes/radii can produce invalid geometry.

## Facts
- Skill openscad-cad v1.0.0 by hermes-curator, MIT license; tags: openscad, cad, gridfinity, parametric, samba, verification; related skill samba-mount-access.
- Agent's SSH terminal is TCC-blocked from writing to /Volumes/* (Samba), but reads from /Volumes/* are allowed; writes must go through native fs.
- Workflow: author/edit in /tmp (local APFS), copy file there, then push with rsync -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" /tmp/x.scad pve.local:/home/projects/<path>/x.scad.
- Compile-verify with native headless OpenSCAD: openscad -o /tmp/out.stl /Volumes/projects/.../entry.scad; inspect Facets, Status: NoError, and any ERROR:/Parser error: lines.
- Do not use -D to override parameters: a file-local assignment (e.g. scoop_weight = 0;) shadows -D scoop_weight=1, so -D silently does nothing. Edit the value in the file with patch, push, then render.
- The .scad must stay inside the project tree, not a detached /tmp copy, because OpenSCAD resolves include/use relative to the file's location; rendering from the mounted path is fine.
- For reverts, never run git checkout on /Volumes/... (TCC-blocked); instead ssh pve.local 'cd /home/projects/<path> && git checkout -- modules/foo.scad entry.scad', then confirm from Mac with cd /Volumes/projects/<path> && git status --short (reads OK).
- For STL reverse engineering (no .scad source), use trimesh + numpy rather than OpenSCAD; trimesh.load_mesh; vertices may be in absolute world coordinates (e.g. x=181..215), not centered at origin.
- True axis of a cylindrical part is the XY bounding-box center ((min+max)/2 for x and y), NOT the vertex mean/centroid (centroid is offset for hollow tubes).
- Radial profile per Z slice: r = |vertex - axis|; split walls by percentiles outer = percentile(r, 92), inner = percentile(r, 8) to separate body OD from internal/external thread.
- Body OD is not thread diameter; measure thread crest diameter (max r in the threaded Z-zone) separately. In this session body OD was 34.29 mm (r=17.146) while the thread crest differed.
- Reference script: references/stl-reverse-engineering.md.

## Concepts
- OpenSCAD
- parametric CAD
- Gridfinity
- Samba mount
- TCC sandbox / file permissions
- rsync over SSH
- OpenSCAD headless verification
- STL reverse engineering
- trimesh
- numpy percentiles

## Files
- `/tmp`
- `/Volumes/*`
- `references/stl-reverse-engineering.md`

_Importance: 6 · Confidence: 1_
