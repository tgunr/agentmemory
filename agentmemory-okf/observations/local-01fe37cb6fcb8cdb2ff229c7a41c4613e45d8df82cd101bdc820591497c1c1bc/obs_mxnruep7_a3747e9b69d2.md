---
type: file_edit
title: Refactor coordinate cleaning in dxf_complexity.py
description: Replacing manual duplicate removal with _clean_xy utility
resource: agentmemory://observation/obs_mxnruep7_a3747e9b69d2
tags: ["code refactoring", "coordinate cleaning", "duplicate removal", "DXF processing", "file_edit"]
timestamp: 2026-12-14T21:15:17.611803+00:00
source: agentmemory
session_id: local-01fe37cb6fcb8cdb2ff229c7a41c4613e45d8df82cd101bdc820591497c1c1bc
importance: 5
confidence: 1
---
# Summary

The code was refactored to use a more centralized _clean_xy function for coordinate cleaning instead of an inline loop. This simplifies the logic for removing duplicate points in DXF complexity calculations.

## Facts
- Removed manual loop for dropping consecutive duplicate points.
- Replaced with a call to the internal helper function _clean_xy.
- Removed the slicing restriction _MAX_POINTS_PER_PATH in the point generation step.

## Concepts
- code refactoring
- coordinate cleaning
- duplicate removal
- DXF processing

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_f54812bc/dxf_complexity.py`

_Importance: 5 · Confidence: 1_
