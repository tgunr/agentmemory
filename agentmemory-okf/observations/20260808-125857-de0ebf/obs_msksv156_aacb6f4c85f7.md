---
type: file_write
title: Fresh ad-hoc verification script written for lens auto-apply override behavior
description: Written to /private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-verify-auto-off-fresh.py
resource: agentmemory://observation/obs_msksv156_aacb6f4c85f7
tags: ["lens auto-apply override", "Camera Grid", "verification script", "perforated mask", "file_write"]
timestamp: 2026-08-08T20:01:56.102500+00:00
source: agentmemory
session_id: 20260808_125857_de0ebf
importance: 4
confidence: 1
---
# Summary

A Python verification script was written to test the Camera Grid lens auto-apply default-off behavior with apply_override. It confirms that with auto-apply off, hole and spacing retain defaults, the button override path applies optimum values, and auto-on applies without explicit override. The script also validates compilation of four source files and lens_optics preset calculations.

## Facts
- 3425 bytes written to /private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-verify-auto-off-fresh.py
- Script verifies lens_auto_var defaults to False in perforated_mask_app.py
- Checks apply_override parameter exists on _on_lens_compute
- Confirms button command passes apply_override=True
- Tests gate condition: apply_override or lens_auto_var.get()
- Validates auto-off launch leaves hole at 0.25 and spacing at 0.40
- Validates auto-off button path sets hole ≈ 0.7238 and spacing ≈ 1.0238
- Validates auto-on path applies optimum without override
- Compiles perforated_mask_app.py, perforated_mask.py, lens_optics.py, mask_calculator.py
- Checks lens_optics preset axis-p5655 optimum hole_mm ≈ 0.7238

## Concepts
- lens auto-apply override
- Camera Grid
- verification script
- perforated mask

## Files
- `/private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-verify-auto-off-fresh.py`

_Importance: 4 · Confidence: 1_
