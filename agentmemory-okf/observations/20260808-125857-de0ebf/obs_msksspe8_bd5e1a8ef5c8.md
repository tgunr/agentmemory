---
type: file_edit
title: Restrict lens optimum slider updates to auto-apply or Compute
description: Patch in perforated_mask_app.py changes when optimum hole and spacing values are applied to sliders
resource: agentmemory://observation/obs_msksspe8_bd5e1a8ef5c8
tags: ["Python GUI", "auto-apply", "re-entrancy guard", "slider synchronization", "lens optimum calculation", "file_edit"]
timestamp: 2026-08-08T20:00:07.564355+00:00
source: agentmemory
session_id: 20260808_125857_de0ebf
importance: 7
confidence: 1
---
# Summary

The patch changes behavior so lens optimum values no longer force slider updates during launch-time or scheduled computes. It keeps re-entrancy and refresh suppression while allowing updates when auto-apply is on or the user explicitly clicked Compute. This prevents background computes from unexpectedly altering the user's sliders.

## Facts
- Modified /Users/davec/Camera Grid/scripts/perforated_mask_app.py near line 515
- Replaced the apply condition with (apply_override or self.lens_auto_var.get()) and not self._applying_lens_optimum
- Sliders are updated only when Auto-apply is enabled or apply_override is true; launch-time and scheduled computes only display information
- The patch retains the _applying_lens_optimum re-entrancy guard and _suppress_refresh try/finally around setting hole_var and spacing_var to rounded hole_disp and pitch_disp, then calls self.refresh()
- Patch result reported success true and lint status ok

## Concepts
- Python GUI
- auto-apply
- re-entrancy guard
- slider synchronization
- lens optimum calculation

## Files
- `/Users/davec/Camera Grid/scripts/perforated_mask_app.py`

_Importance: 7 · Confidence: 1_
