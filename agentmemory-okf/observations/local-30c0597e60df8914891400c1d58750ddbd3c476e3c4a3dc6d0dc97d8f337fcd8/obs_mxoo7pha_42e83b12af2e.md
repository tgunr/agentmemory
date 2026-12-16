---
type: file_edit
title: Optimize ink_table lookup logic
description: Refactoring luminance to ink mapping in goldmap.py
resource: agentmemory://observation/obs_mxoo7pha_42e83b12af2e
tags: ["lookup table", "nearest neighbor", "numpy", "luminance mapping", "file_edit"]
timestamp: 2026-12-15T12:21:25.822631+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 5
confidence: 1
---
# Summary

The `ink_table` function was refactored to improve performance and clarity. Instead of iterating through all candidates for every luminance value, it now finds the nearest ground value directly.

## Facts
- Replaced the O(N) loop over candidates with an O(1) nearest-neighbor search using min() and a lambda key.
- Added a guard clause to handle empty candidate lists.
- Updated docstring to reflect the new "measured away from nearest ground" logic.

## Concepts
- lookup table
- nearest neighbor
- numpy
- luminance mapping

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/goldmap.py`

_Importance: 5 · Confidence: 1_
