---
type: file_edit
title: Replace merge_tags with merge_sidecar in axis override mutation
description: Fix sidecar merge call in mutate() handler of server.py
resource: agentmemory://observation/obs_muqhpce0_9ea030143f28
tags: ["sidecar metadata", "axis override mutation", "HTTPException 400", "FastAPI server endpoint", "file_edit"]
timestamp: 2026-10-02T04:55:36.694580+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 4
confidence: 1
---
# Summary

Renamed/updated the helper call used inside the mutate closure so axis lookups use merge_sidecar instead of merge_tags, consistent with the sidecar-based data model. This corrects the source of the current axis value before checking for a key to override.

## Facts
- In mutate(sidecar, payload) at ~line 455, changed merge_tags(sidecar)["axes"].get(axis) to merge_sidecar(sidecar)["axes"].get(axis)
- Function validate_axis_key(payload.get("axis", "")) and the HTTPException 400 "axis {axis} has no current value to override" remain unchanged
- Patch applied successfully; lint status ok
- Warning: server.py was previously read with offset/limit pagination (partial view)

## Concepts
- sidecar metadata
- axis override mutation
- HTTPException 400
- FastAPI server endpoint

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
