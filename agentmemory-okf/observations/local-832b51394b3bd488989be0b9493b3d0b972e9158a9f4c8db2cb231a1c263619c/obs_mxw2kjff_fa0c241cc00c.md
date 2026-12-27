---
type: CommandRun
title: Reviewed scored leads from leads_live2.jsonl
description: Two Reddit leads scored 75/100, both with concrete paid work potential
resource: agentmemory://observation/obs_mxw2kjff_fa0c241cc00c
tags: ["lead scoring", "DXF file prep", "CNC post processor", "laser cutting workflow", "commandrun"]
timestamp: 2026-12-20T16:37:42.363753+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

A terminal command read and printed the two scored leads from leads_live2.jsonl. Both scored 75 and involve paid file-prep/CAD work: one a DXF repair for laser cutting, the other a CNC post-processor fix. These are actionable outreach candidates matching the workspace's file-prep and gcode skills.

## Facts
- Lead 1 (score 75): r/lasercutting thread about repairing a DXF from Illustrator with open contours and duplicate lines for LightBurn; skills dxf-vector-files, raster-to-cut-file, xtool-material-merge, cad-pattern-classifier; poster offers to pay for file cleanup
- Lead 2 (score 75): r/CNC thread about a working post processor for Onefinity Journeyman using VCarve; skills gcode-resume, slicer-automation, cad-pattern-classifier, network-infrastructure; poster blocked by generic G-code errors
- Source file: /tmp/leads_live2.jsonl; both leads describe concrete machine/software problems with explicit willingness to pay or get help

## Concepts
- lead scoring
- DXF file prep
- CNC post processor
- laser cutting workflow

## Files
- `/tmp/leads_live2.jsonl`

_Importance: 5 · Confidence: 1_
