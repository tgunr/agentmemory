---
type: FileRead
title: Read perforated_mask_app.py UI implementation
description: Inspecting Tkinter GUI structure for mask generation
resource: agentmemory://observation/obs_mws949gw_4ecf6ebd0cec
tags: ["Tkinter GUI", "perforated mask generation", "unit-aware scaling", "hexagonal grid staggering", "conditional UI rendering", "fileread"]
timestamp: 2026-11-22T19:50:13.225498+00:00
source: agentmemory
session_id: 20260806_084129_e170ed
importance: 3
confidence: 1
---
# Summary

Read a segment of the perforated mask application script to understand the GUI layout. This reveals the control parameters available to the user for generating perforated masks and the dependency on an optional lens optics module.

## Facts
- The GUI uses Tkinter with custom scale widgets (_add_scale) for parameters like Hole Size, Spacing, and Feather.
- Includes image size controls (Width/Height) and grid configuration (Width/Height, Offsets, Margin).
- Supports a "Stagger rows (hex)" option via a Checkbutton.
- Contains a conditional "Lens / Optics" panel that depends on the presence of HAS_LENS_OPTICS.
- The UI handles unit-aware image sizes and provides hints to users.

## Concepts
- Tkinter GUI
- perforated mask generation
- unit-aware scaling
- hexagonal grid staggering
- conditional UI rendering

## Files
- `/Volumes/projects/UV/Camera Grid/scripts/perforated_mask_app.py`

_Importance: 3 · Confidence: 1_
