---
type: file_write
title: Created lens auto-apply off verification script
description: Test script for the Camera Grid app verifying the new default behavior of lens auto-compute
resource: agentmemory://observation/obs_mskssxlt_9e5e4dbf5e2e
tags: ["auto-apply default off", "lens calibration compute", "perforated mask app", "mock variables", "Tkinter BooleanVar", "file_write"]
timestamp: 2026-08-08T20:00:18.205529+00:00
source: agentmemory
session_id: 20260808_125857_de0ebf
importance: 6
confidence: 1
---
# Summary

A verification script was created to ensure the new auto-apply default is off for the Camera Grid perforated mask app. It mocks the app variables and exercises MaskApp._on_lens_compute in both auto-off and auto-on modes. The test passes when launch compute only displays information while the button or auto mode applies the computed values.

## Facts
- Wrote a 2779-byte Python test script at /private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-verify-autoff.py
- Verifies that with lens_auto_var defaulting to False, launch-time MaskApp._on_lens_compute() populates lens info but leaves hole_var at 0.25 and spacing_var at 0.40 unchanged
- Confirms that calling _on_lens_compute(apply_override=True) or using auto=True applies hole 0.7238 and spacing 1.0238
- Checks that perforated_mask_app.py source contains the literal "lens_auto_var = BooleanVar(value=False)"
- Test harness mocks hole/spacing defaults, unit mm, stagger False, lens preset axis-p5655, sensor width 4.80, wall 0.30, ghost 20, and resolution 1920

## Concepts
- auto-apply default off
- lens calibration compute
- perforated mask app
- mock variables
- Tkinter BooleanVar

## Files
- `/private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-verify-autoff.py`

_Importance: 6 · Confidence: 1_
