---
type: file_edit
title: Patched openscad-cad skill documentation (SKILL.md)
description: skill_manage patch action on skill 'openscad-cad'
resource: agentmemory://observation/obs_mssx0xms_e6b19b054592
tags: ["OpenSCAD CAD", "skill documentation", "mirror transformation", "boolean test", "file_edit"]
timestamp: 2026-08-14T12:20:39.360117+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 5
confidence: 1
---
# Summary

A documentation patch was applied to the openscad-cad skill's SKILL.md, expanding guidance on how to orient scoop solids relative to target cavity coordinate frames. The edit adds specifics about Z ranges, Y-side wall determination, mirror operations, and a marker-cube boolean test for verifying correct placement before declaring a feature complete.

## Facts
- Tool: skill_manage, action: patch, skill name: openscad-cad
- Replaced documentation text in SKILL.md about aligning scoop solids to cavity coordinate frames
- Added detail: reference fork scoop solid spans lower half of Z (−size_mm.z .. −size_mm.z/2) and sits at Y −scoop..0
- Added instruction: if target front wall is +Y, apply mirror([0,1,0])
- Added reference to marker-cube boolean test in references/gridfinity-scoop-port.md for bottom-vs-top proof
- Result: success, 1 replacement made

## Concepts
- OpenSCAD CAD
- skill documentation
- mirror transformation
- boolean test

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
