---
type: FileRead
title: Read perforated_mask_app.py lines 497-571: unit switching and lens optimum
description: Partial read of Tkinter app logic for unit conversion and lens optimum display
resource: agentmemory://observation/obs_mskss6x2_138530f44f4c
tags: ["Tkinter", "unit conversion", "re-entrancy guard", "scale range clamping", "perforated mask", "lens optimum calculation", "open area and light loss", "fileread"]
timestamp: 2026-08-08T19:59:43.592570+00:00
source: agentmemory
session_id: 20260808_125857_de0ebf
importance: 3
confidence: 1
---
# Summary

This read inspected the unit-selection and lens-optimum portions of the perforated mask Tkinter app. It shows careful re-entrancy handling (flags _applying_lens_optimum, _converting, _suppress_refresh) and a documented Tkinter pitfall: scale range updates clamp bound variables, so old values must be captured before reconfiguring scales. Unit conversion logic handles mm, inch (÷25.4), and px (×PX_PER_MM).

## Facts
- File /Users/davec/Camera Grid/scripts/perforated_mask_app.py has 1025 total lines, 41096 bytes; this read covered offset 497, limit 75 (lines 497-571), truncated.
- Unit display logic: "mm" uses result.hole_mm/result.pitch_mm directly; "inch" divides by 25.4; "px" multiplies by PX_PER_MM.
- Lens info text formatted as: Optimum hole {hole_mm:.3f}mm, pitch {pitch_mm:.3f}mm, wall {wall_mm:.2f}mm, open area {open_area*100:.1f}%, light loss {light_loss_stops:.2f} stops, ghost {ghost_offset_px:.0f}px @ tele, plus result.notes; set via self._lens_info_text.
- Applying lens optimum to sliders is guarded by self._applying_lens_optimum and self._suppress_refresh flags; sets hole_var and spacing_var rounded to 4 decimals, then calls self.refresh().
- _on_unit_change() returns early if self._converting is True or unit unchanged from self.prev_unit.
- _on_unit_change captures old values BEFORE updating scale ranges because Tkinter clamps bound variables during configure(); order is _update_all_scale_ranges(), _update_slider_resolutions(), then convert_value() per variable.
- Converted variables: hole_var, spacing_var, feather_var, grid_w_var, grid_h_var, grid_x_var, grid_y_var, margin_var, img_w_var, img_h_var.
- _on_unit_change sets prev_unit = new_unit, clears _converting and _suppress_refresh, then calls refresh().

## Concepts
- Tkinter
- unit conversion
- re-entrancy guard
- scale range clamping
- perforated mask
- lens optimum calculation
- open area and light loss

## Files
- `/Users/davec/Camera Grid/scripts/perforated_mask_app.py`

_Importance: 3 · Confidence: 1_
