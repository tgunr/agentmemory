---
type: file_edit
title: Added double-fill guard to multiboard_gapfill.py
description: Prevents re-processing G-code already containing gap-fill layers
resource: agentmemory://observation/obs_muplotdb_f5aedcb3c6a9
tags: ["guard clause", "idempotency protection", "G-code processing", "file_edit"]
timestamp: 2026-10-01T13:59:24.331240+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A guard check was added to the gap-fill function to detect if input G-code already contains multiboard-gap-fill layers, raising FillError to refuse double-filling. This prevents accidental reprocessing of already-filled prints.

## Facts
- File: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Added guard: if 'multiboard-gap-fill' in text, raise FillError('input already contains multiboard-gap-fill layers - refusing to double-fill.')
- Guard inserted before lines = text.splitlines(keepends=True)
- Lint status: ok

## Concepts
- guard clause
- idempotency protection
- G-code processing

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
