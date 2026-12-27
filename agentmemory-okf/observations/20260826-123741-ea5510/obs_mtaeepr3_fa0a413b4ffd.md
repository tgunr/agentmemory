---
type: discovery
title: OpenSCAD CAD skill: author locally, push via rsync, verify headless
description: Skill openscad-cad loaded; documents workflow for Samba-mounted .scad projects
resource: agentmemory://observation/obs_mtaeepr3_fa0a413b4ffd
tags: ["OpenSCAD", "Samba mount access", "rsync over SSH", "headless rendering", "parametric CAD verification", "vertex dump", "GridFinity", "discovery"]
timestamp: 2026-08-26T17:59:20.796962+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 6
confidence: 1
---
# Summary

The openscad-cad skill documents a workflow for editing and verifying OpenSCAD projects stored on a Samba mount. Because the agent cannot write the mount directly (TCC-blocked), it must author in /tmp, push via rsync over SSH to pve.local, and verify by headless OpenSCAD render. It also mandates vertex-coordinate dumps rather than bounding boxes to prove which wall a cut lands on, and warns that -D is shadowed by in-file assignments.

## Facts
- Files live under /Volumes/* (Samba) which the agent's SSH terminal is TCC-blocked from writing; reads are fine.
- Author locally in /tmp (writable APFS), copy target file there first.
- Push to backing store via native fs: rsync -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" /tmp/x.scad pve.local:/home/projects/<path>/x.scad
- Compile-verify on Mac with headless OpenSCAD: openscad -o /tmp/out.stl /Volumes/projects/.../entry.scad; inspect Facets, Status NoError, and ERROR/Parser error lines.
- To change a parameter for a test, edit it in the file, not with -D: file-local assignment (e.g. scoop_weight = 0;) shadows -D scoop_weight=1, so -D silently does nothing.
- Rendering reads from mounted path is fine; OpenSCAD resolves include/use relative to file location, so file MUST live inside project tree, never a detached /tmp copy.
- Revert on native fs, not on mount: ssh pve.local 'cd /home/projects/<path> && git checkout -- modules/foo.scad entry.scad'; then confirm from Mac with git status --short.
- Bounding-box probe is insufficient to confirm cut placement; dump actual vertex coordinates and inspect distinct X/Y value sets.
- Full-width notch spanning both Y walls has symmetric bbox (Y -21..21) hiding back-wall cuts; distinct styles must show distinct midX (left ~-10.5, center 0, right ~+10.5).
- Wall is dominant Y sign: +Y = front (matches Ext default_fingerslide_walls=[1,0,0,0], index 0); notch at Ymax~+25 sits on front wall; reaching Y~-25 means it cuts back too ("ledge" symptom).

## Concepts
- OpenSCAD
- Samba mount access
- rsync over SSH
- headless rendering
- parametric CAD verification
- vertex dump
- GridFinity

## Files
- `/Volumes/projects/.../entry.scad`

_Importance: 6 · Confidence: 1_
