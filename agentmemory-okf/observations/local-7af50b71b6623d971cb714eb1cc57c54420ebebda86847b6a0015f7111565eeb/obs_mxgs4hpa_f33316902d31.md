---
type: Observation
title: xTool Material Merge skill: merging .mxs material exports
description: Skill documentation for combining multiple .mxs exports of the same physical material into one
resource: agentmemory://observation/obs_mxgs4hpa_f33316902d31
tags: ["xTool Studio", ".mxs material export", "ZIP container", "parameter schemes (Cut, Score, Engrave)", "material.json schema", "Python zipfile/json merge", "effect image preservation", "observation"]
timestamp: 2026-12-09T23:48:44.830688+00:00
source: agentmemory
session_id: local-7af50b71b6623d971cb714eb1cc57c54420ebebda86847b6a0015f7111565eeb
importance: 3
confidence: 1
---
# Summary

The agent loaded the xtool-material-merge skill, which documents a Python workflow for combining separate .mxs exports (e.g. Cut and Score) of the same material into one material entry. The skill explains the ZIP structure, inspection steps, and a script that merges paraSettings while preserving each scheme's effect images. This is relevant for future xTool material consolidation tasks.

## Facts
- Skill name: xtool-material-merge, version 1, author Hermes Agent, license MIT; description says to use when multiple .mxs files cover the same material and want to merge them.
- .mxs is a ZIP container containing manifest.json, materials/material.json, and image assets; material.json holds _exportedFrom, _exportedAt, and materials[] with paraSettings (Cut/Score/Engrave schemes including processingTypeCode and effectImage).
- Image layout: materials/images/<materialId>/cover.webp and per-scheme local_param_<id>/effect.webp; each scheme's effect image must be preserved.
- Prerequisites: xTool Studio 1.8+ (.mxs support), exported .mxs files, Python 3 with standard library only (json, zipfile, os).
- Merge approach: unzip each .mxs, identify master (keep) and donor (merge in), extend master_mat paraSettings with donor paraSettings, set paramCount and effectCount to the new length, append names (name and nameMulti en) with " + ", write material.json back, then update manifest exportSource snapshot with the master materialId; example work dir /tmp/hermes-verify-mxs/merge-work.
- xTool Studio has no built-in merge-materials feature, hence the manual Python merge.

## Concepts
- xTool Studio
- .mxs material export
- ZIP container
- parameter schemes (Cut, Score, Engrave)
- material.json schema
- Python zipfile/json merge
- effect image preservation

## Files
- `/tmp/hermes-verify-mxs/merge-work`

_Importance: 3 · Confidence: 1_
