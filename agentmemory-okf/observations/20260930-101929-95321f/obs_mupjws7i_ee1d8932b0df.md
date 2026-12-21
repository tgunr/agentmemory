---
type: file_edit
title: Updated stride_gaps separator logic in multiboard_gapfill.py
description: Patch to /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
resource: agentmemory://observation/obs_mupjws7i_ee1d8932b0df
tags: ["G-code stacked print gap filling", "layer-height plane calculations", "object pitch and contiguous stack handling", "Python function refactor", "file_edit"]
timestamp: 2026-10-01T13:09:36.783764+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 7
confidence: 1
---
# Summary

The edit changes how separator layers are placed for user-specified object pitch in multi-board stacked prints, replacing absolute stride multiples with cumulative pitch from the first plane. This affects generated G-code fill and shift behavior for contiguous stacks versus real air gaps.

## Facts
- Replaced stride_gaps() so stride is interpreted as the Z of object 2's first layer, with object 1 spanning 0.2..6.2 and a 0.2 gap example using stride 6.6.
- New object-k first layer is B_k = planes[0] + k * (stride - planes[0]); the separator input plane is B_k - med when that plane is missing, or B_k when occupied for a contiguous stack.
- For a contiguous stack where sep_in exists, the entry uses {'donor': donor, 'sep_in': sep_in, 'shift': True} and material at/above the separator shifts up one layer height.
- For a real air gap, sep_in is missing and B_k exists or B_k is past the last plane; the entry uses the same keys with shift False.
- New function returns early when pitch = stride - planes[0] is no greater than med, skips sep_in below med/2 or when no donor plane exists, and stops when sep_in passes planes[-1] plus 1e-6.
- Old implementation computed k * stride - med and returned entries with 'below', 'above', and 'missing' keys; the patch replaces those with 'donor' and 'sep_in'.
- Patch applied successfully and lint status is ok.

## Concepts
- G-code stacked print gap filling
- layer-height plane calculations
- object pitch and contiguous stack handling
- Python function refactor

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 7 · Confidence: 1_
