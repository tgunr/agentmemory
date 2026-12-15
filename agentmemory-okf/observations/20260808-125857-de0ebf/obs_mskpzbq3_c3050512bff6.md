---
type: file_edit
title: Implement lens optics parameter binding and computation logic
description: Updating perforated_mask_app.py to handle lens presets and recomputations
resource: agentmemory://observation/obs_mskpzbq3_c3050512bff6
tags: ["Tkinter variable tracing", "Debounced computation", "Lens optics presets", "Computational geometry", "file_edit"]
timestamp: 2026-08-08T18:41:17.579803+00:00
source: agentmemory
session_id: 20260808_125857_de0ebf
importance: 7
confidence: 1
---
# Summary

The code was updated to support advanced lens optics calculations. It now includes logic for binding UI variables, managing lens presets, and scheduling debounced recomputations of the grid optimum based on optical parameters.

## Facts
- Added _bind_lens_vars to trace changes in lens preset and stagger variables.
- Implemented _on_lens_preset_change to auto-populate sensor width and resolution from LENS_PRESETS.
- Implemented _schedule_lens_recompute using root.after to debounce computations.
- Added _collect_lens_criteria to validate and extract lens parameters (focal, fnum, sensor, resolution, wall, ghost, stagger).
- Integrated compute_fine_grid_optimum to perform calculations when valid criteria are met.

## Concepts
- Tkinter variable tracing
- Debounced computation
- Lens optics presets
- Computational geometry

## Files
- `/Volumes/projects/uv/Camera Grid/scripts/perforated_mask_app.py`

_Importance: 7 · Confidence: 1_
