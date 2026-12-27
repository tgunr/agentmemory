---
type: discovery
title: OpenSCAD CAD skill viewed
description: skill_view for openscad-cad
resource: agentmemory://observation/obs_mtadn5mu_fb8fe7fcdc25
tags: ["OpenSCAD", "Samba mount", "TCC-blocked writes", "STL vertex dump", "discovery"]
timestamp: 2026-08-26T17:37:55.012002+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

The agent viewed the openscad-cad skill, which documents how to edit OpenSCAD projects on a Samba mount where direct writes are TCC-blocked. It prescribes authoring in /tmp, rsyncing to the Samba backing store via SSH, headless OpenSCAD compilation, in-file parameter edits, and native-fs git operations for reverts. It also includes an STL vertex-dump method to confirm which wall a cut affects.

## Facts
- Skill name: openscad-cad; description: Use when editing/verifying OpenSCAD on a Samba mount.
- Tags: openscad, cad, gridfinity, parametric, samba, verification; related skill: samba-mount-access.
- Author: hermes-curator; version: 1.0.0; license: MIT.
- Workflow: author locally in /tmp, rsync to Samba backing store via ssh to pve.local, compile-verify with headless OpenSCAD, revert via native-fs git checkout.
- Parameter changes must be edited in-file (shadows -D); writes to /Volumes/* Samba mount are TCC-blocked, reads are fine.
- STL vertex-dump technique included to verify which wall a cut lands on beyond bounding-box checks.

## Concepts
- OpenSCAD
- Samba mount
- TCC-blocked writes
- STL vertex dump

## Files
- `openscad-cad`

_Importance: 5 · Confidence: 1_
