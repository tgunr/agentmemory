---
type: file_edit
title: Update luminance gain logic in goldmap.py
description: Refining brightness adjustment rules for faint artwork
resource: agentmemory://observation/obs_mxoojx73_b31c730cc42a
tags: ["luminance gain", "signal amplification", "image processing", "contrast enhancement", "file_edit"]
timestamp: 2026-12-15T12:30:55.695589+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 6
confidence: 1
---
# Summary

Modified the gain calculation logic in goldmap.py to better handle low-contrast scenarios. The update introduces more granular gain rules, specifically a 'rescue' mode to amplify very faint luminance signals that would otherwise be lost.

## Facts
- Added 'gain_rule' metadata to the info dictionary ('none', 'faint', or 'rescue').
- Implemented a 'rescue' rule for near-empty results where luminance difference is minimal (vals.size / ink.size < 0.03).
- The 'rescue' rule uses a higher gain ceiling (up to 6.0) compared to the 'faint' rule (up to 3.5).
- Logic handles edge cases where artwork is almost invisible against its background field.

## Concepts
- luminance gain
- signal amplification
- image processing
- contrast enhancement

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/goldmap.py`

_Importance: 6 · Confidence: 1_
