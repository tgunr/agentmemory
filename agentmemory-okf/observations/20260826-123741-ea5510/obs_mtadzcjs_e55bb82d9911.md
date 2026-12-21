---
type: discovery
title: Viewed openscad-cad skill definition
description: skill_view returned metadata and workflow for editing/verifying OpenSCAD on a Samba mount
resource: agentmemory://observation/obs_mtadzcjs_e55bb82d9911
tags: ["OpenSCAD CAD workflow", "Samba mount TCC write blocking", "rsync over SSH", "headless OpenSCAD compilation", "STL vertex dump verification", "parametric CAD -D parameter shadowing", "GridFinity", "discovery"]
timestamp: 2026-08-26T17:47:23.845845+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the complete definition of the openscad-cad skill, which governs how to edit and verify OpenSCAD CAD files stored on a Samba mount that is TCC-blocked from direct writes by the agent's SSH terminal. The skill prescribes a local-edit-then-rsync workflow using /tmp as a staging area, headless OpenSCAD compilation on the Mac for geometry verification, and STL vertex-dump analysis to confirm which wall a cut lands on instead of relying on bounding boxes. This matters because it establishes the correct procedure for working with GridFinity-style parametric OpenSCAD projects under mount write restrictions.

## Facts
- Skill name: openscad-cad, version 1.0.0, author: hermes-curator, license: MIT
- Description: Use when editing/verifying OpenSCAD on a Samba mount
- Tags: openscad, cad, gridfinity, parametric, samba, verification
- Related skill: samba-mount-access
- Workflow: author locally in /tmp (writable APFS), push via rsync over SSH to Samba backing store, compile-verify headless on Mac with native OpenSCAD
- Parameter changes must be edited directly in the .scad file because a file-local assignment shadows -D, making -D silently do nothing
- Reverts must be done via git checkout on the native filesystem (ssh pve.local), never directly on /Volumes/* due to TCC write blocking
- Wall/cut verification uses STL vertex coordinate dumps (distinct X and Y sets) rather than bounding-box probes, since symmetric bboxes can hide dual-wall cuts
- OpenSCAD resolves include/use relative to file location, so the file must live inside the project tree, not a detached /tmp copy

## Concepts
- OpenSCAD CAD workflow
- Samba mount TCC write blocking
- rsync over SSH
- headless OpenSCAD compilation
- STL vertex dump verification
- parametric CAD -D parameter shadowing
- GridFinity

## Files
- `/Volumes/*`
- `/tmp`

_Importance: 4 · Confidence: 1_
