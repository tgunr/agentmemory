---
type: file_edit
title: Rename merge_tags to merge_sidecar in server.py axis delete handler
description: Axis delete mutation now reads current value from merge_sidecar
resource: agentmemory://observation/obs_muqhpg6p_d5593a5be099
tags: ["sidecar metadata", "axis deletion handler", "merge_sidecar helper", "FastAPI HTTPException", "refactor rename", "file_edit"]
timestamp: 2026-10-02T04:55:41.615571+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 3
confidence: 1
---
# Summary

A one-line refactor in the imgTag+ server replaced the merge_tags helper with merge_sidecar when fetching the axis's current value in the axis-deletion endpoint. This aligns the delete handler with the renamed/updated sidecar merge helper, preserving the 400 error behavior when no value exists. The edit succeeded with clean lint.

## Facts
- In /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py, inside the mutate(sidecar, payload) function (around line 482), the call merge_tags(sidecar) was replaced with merge_sidecar(sidecar).
- The changed line looks up the current axis value: current = merge_sidecar(sidecar)["axes"].get(axis), after axis = validate_axis_key(payload.get("axis", "")).
- If no current key exists for the axis, the handler still raises HTTPException(status_code=400, detail=f"axis {axis} has no current value to delete").
- The patch applied successfully and lint returned ok with empty output.

## Concepts
- sidecar metadata
- axis deletion handler
- merge_sidecar helper
- FastAPI HTTPException
- refactor rename

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
