---
type: discovery
title: Viewed openscad-cad skill documentation
description: SKILL.md skill_view for OpenSCAD editing on Samba mount
resource: agentmemory://observation/obs_mssx0joi_24ef8b9a3e64
tags: ["OpenSCAD CAD editing & verification", "Samba mount write workaround via rsync", "OpenSCAD headless rendering and facet count comparison", "Parameter shadowing with -D flag", "discovery"]
timestamp: 2026-08-14T12:20:21.274167+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 4
confidence: 1
---
# Summary

Retrieved the openscad-cad skill documentation from SKILL.md, which defines a workflow for editing OpenSCAD CAD files (including GridFinity forks) when .scad files live on a Samba mount that the agent cannot write directly. It prescribes authoring locally in /tmp, pushing via rsync over SSH, verifying with headless OpenSCAD, and detecting silent no-ops by comparing facet counts between feature-off and feature-on renders. Key warnings include parameter shadowing by -D and the need to probe cutter solid coordinate frames to avoid upside-down placements.

## Facts
- Skill name: openscad-cad, version 1.0.0, author: hermes-curator, file: SKILL.md
- Tags: openscad, cad, gridfinity, parametric, samba, verification; related skill: samba-mount-access
- Workflow: author .scad locally in /tmp, push via rsync to Samba mount (agent SSH terminal TCC-blocked from writing /Volumes directly)
- Headless OpenSCAD verification: openscad -o /tmp/out.stl /Volumes/.../entry.scad; check Status: NoError and facet count
- Critical gotcha: file-local param assignment shadows -D, so -D silently does nothing; must edit parameter in the file directly
- Verification discipline requires both manifold status AND differing facet count between feature-off and feature-on states
- Probe cutter solid bounding box via STL vertex parsing to confirm coordinate-frame alignment before trusting placement

## Concepts
- OpenSCAD CAD editing & verification
- Samba mount write workaround via rsync
- OpenSCAD headless rendering and facet count comparison
- Parameter shadowing with -D flag

## Files
- `SKILL.md`

_Importance: 4 · Confidence: 1_
