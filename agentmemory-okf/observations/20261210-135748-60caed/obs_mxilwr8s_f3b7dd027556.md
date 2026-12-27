---
type: file_edit
title: Updated art-sheet-splitting skill with transparent background and keying rules
description: skill_manage applied 3 patches to art-sheet-splitting
resource: agentmemory://observation/obs_mxilwr8s_f3b7dd027556
tags: ["skill_manage patch operations", "SVG emission", "white key-out / flood fill", "dangling reference lint warning", "file_edit"]
timestamp: 2026-12-11T06:30:18.604564+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

Three patches were applied to the art-sheet-splitting skill via skill_manage. The changes revise SVG emission to require transparent backgrounds without white rects, add rules for safe white key-out using border flood-fill with rim feathering, and insert a references section. A lint warning flags a dangling reference to a non-existent print-layer-production.md file.

## Facts
- Tool: skill_manage, skill: art-sheet-splitting, 3 patch operations applied successfully
- SVG emission guidance changed: width/height/viewBox in mm, standalone files, transparent background (no white rect), key out only outer white with 1-2 px rim feathering
- Added warning against global white key-out; flood fill from border pixels only to preserve enclosed whites like animal bodies and eye highlights
- Added References section pointing to references/print-layer-production.md before Templates heading
- lint warning: dangling-reference for references/print-layer-production.md, which does not exist in the skill directory
- Task ID: 03f62a82-b8b6-437b-9887-bec0b747a205

## Concepts
- skill_manage patch operations
- SVG emission
- white key-out / flood fill
- dangling reference lint warning

## Files
- `art-sheet-splitting`
- `references/print-layer-production.md`

_Importance: 5 · Confidence: 1_
