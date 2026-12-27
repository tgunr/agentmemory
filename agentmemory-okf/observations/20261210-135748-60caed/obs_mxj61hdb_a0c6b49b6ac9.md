---
type: file_edit
title: skill_manage applied 3 patches to art-sheet-splitting skill
description: Expanded guidance on cut geometry, sheet profiling, source preservation, and SVG registration
resource: agentmemory://observation/obs_mxj61hdb_a0c6b49b6ac9
tags: ["art-sheet-splitting", "cut file geometry vs print art", "SVG  transform registration", "rsync source preservation", "file_edit"]
timestamp: 2026-12-11T15:53:51.407477+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

The skill_manage tool applied three successful patches to the "art-sheet-splitting" skill documentation, expanding best practices for physical geometry sourcing, row/column boundary detection, source file preservation, and cut/print registration using SVG transforms within the original document coordinate system.

## Facts
- Tool: skill_manage, tool_call_id: call_0e776fe7784f3ab383b4a217, duration: 2351 ms
- Three patch operations applied to skill "art-sheet-splitting", all succeeded
- Patch 1 added: app canvas wins over raster aspect, keep canvas as named constant, report art size and dpi after regenerating
- Patch 2 added: app chrome pollutes row/column profile, restrict band to sheet bbox scanline, never key out white globally
- Patch 3 added: preserve source via rsync -av (never mv), write to new dir, reuse cut SVG verbatim with  + matching transform, avoid redrawing cut geometry unless requested
- No errors, no secrets exposed

## Concepts
- art-sheet-splitting
- cut file geometry vs print art
- SVG  transform registration
- rsync source preservation

## Files
- `skill:art-sheet-splitting`

_Importance: 5 · Confidence: 1_
