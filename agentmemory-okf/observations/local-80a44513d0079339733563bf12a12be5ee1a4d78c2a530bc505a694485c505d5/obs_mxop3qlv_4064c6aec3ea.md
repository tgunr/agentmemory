---
type: FileRead
title: Read acceptance.py script
description: Inspecting the gold mapping acceptance logic
resource: agentmemory://observation/obs_mxop3qlv_4064c6aec3ea
tags: ["gold mapping", "image processing metrics", "Pearson correlation", "luminance analysis", "fileread"]
timestamp: 2026-12-15T12:46:20.275452+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 5
confidence: 1
---
# Summary

The user read the `accept.py` script to understand how the quality of gold mapping is quantitatively evaluated. This script is used to audit the visual quality of the gold effects applied to design thumbnails.

## Facts
- The script `accept.py` performs numeric acceptance checks for gold mapping per asset.
- Key metrics calculated: `ground_med` (median gold luminance near ground), `art_med` (median gold luminance in artwork), `art_dark` (share of artwork pixels too dark), and `corr` (Pearson correlation between edge strength and gold luminance).
- Uses `goldmap` module to render gold and find ground candidates.
- Categorizes designs into classes C, D, L, or A based on hardcoded ID sets.

## Concepts
- gold mapping
- image processing metrics
- Pearson correlation
- luminance analysis

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/deliverables/accept.py`

_Importance: 5 · Confidence: 1_
