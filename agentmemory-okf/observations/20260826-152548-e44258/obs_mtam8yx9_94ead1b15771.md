---
type: discovery
title: OpenSCAD CAD skill loaded: Samba-mount workflow & STL reverse-engineering
description: Skill "openscad-cad" v1.0.0 by hermes-curator
resource: agentmemory://observation/obs_mtam8yx9_94ead1b15771
tags: ["OpenSCAD", "Samba mount", "TCC-blocked writes", "parametric CAD", "Gridfinity", "STL reverse-engineering", "trimesh", "discovery"]
timestamp: 2026-08-26T21:38:49.674339+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 5
confidence: 1
---
# Summary

The openscad-cad skill defines a safe workflow for editing OpenSCAD on a TCC-blocked Samba mount: author in /tmp, push via SSH/rsync to the native store, render/verify on the Mac, and revert on the native fs. It also documents reverse-engineering binary STLs with trimesh, including measuring axes and diameters correctly.

## Facts
- Skill purpose: editing/verifying OpenSCAD projects living on a Samba mount (/Volumes/*).
- Related skill: samba-mount-access (mount↔native path map).
- Author locally in /tmp (writable APFS), then push via rsync over SSH to pve.local native fs: rsync -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" /tmp/x.scad pve.local:/home/projects/<path>/x.scad.
- Agent SSH terminal is TCC-blocked from writing /Volumes/*; reads are fine.
- Compile-verify on Mac with native OpenSCAD headless: openscad -o /tmp/out.stl /Volumes/projects/.../entry.scad; check Facets, Status: NoError, and ERROR/Parser error lines.
- Parameter test changes must be edited IN the file, not via -D, because a file-local assignment shadows -D silently.
- Reverting: run git checkout on native fs via ssh pve.local, then confirm with git status --short on /Volumes path (reads fine); never git checkout on the mount.
- File must live inside project tree for include/use resolution; never render a detached /tmp copy.
- STL reverse-engineering uses trimesh+numpy: vertices in absolute world coords; true cylindrical axis = XY bounding-box center; radial profile via percentiles (outer=92, inner=8); measure thread crest diameter separately from body OD.

## Concepts
- OpenSCAD
- Samba mount
- TCC-blocked writes
- parametric CAD
- Gridfinity
- STL reverse-engineering
- trimesh

## Files
- `/Volumes/projects`

_Importance: 5 · Confidence: 1_
