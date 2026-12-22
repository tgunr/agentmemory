---
type: Observation
title: Viewed openscad-cad skill definition
description: skill_view returned skill content for OpenSCAD CAD editing on Samba mounts
resource: agentmemory://observation/obs_mtakjsg1_58e377ef6158
tags: ["OpenSCAD parametric editing", "Samba mount TCC write blocking", "headless OpenSCAD compilation", "STL reverse engineering with trimesh", "observation"]
timestamp: 2026-08-26T20:51:15.262786+00:00
source: agentmemory
session_id: 20260826_152548_e44258
importance: 3
confidence: 1
---
# Summary

The agent viewed the openscad-cad skill definition, which details how to edit and verify OpenSCAD projects when .scad files live on TCC-blocked Samba mounts. The skill prescribes a local-authoring / rsync-push / headless-render workflow, warns that -D parameter overrides are shadowed by in-file assignments, and covers reverse-engineering binary STLs into parametric OpenSCAD models using trimesh.

## Facts
- Skill name: openscad-cad, version 1.0.0, author hermes-curator, license MIT
- Tags: openscad, cad, gridfinity, parametric, samba, verification
- Related skill: samba-mount-access
- Workflow: author locally in /tmp, push to Samba via rsync over SSH, compile-verify with headless OpenSCAD on Mac
- Parameter changes must be edited in-file; -D is shadowed by file-local assignments
- Reverts must be done via native filesystem git checkout, not on /Volumes mounts (TCC-blocked writes)
- STL reverse engineering uses trimesh + numpy; cylinder axis = XY bounding-box center, not centroid

## Concepts
- OpenSCAD parametric editing
- Samba mount TCC write blocking
- headless OpenSCAD compilation
- STL reverse engineering with trimesh

_Importance: 3 · Confidence: 1_
