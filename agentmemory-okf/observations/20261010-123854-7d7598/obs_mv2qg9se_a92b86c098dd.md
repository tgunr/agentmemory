---
type: CommandRun
title: Parsed Prusa MK4/XL printer models and bed dimensions from JSON
description: Python one-liner over /tmp/ps_models.json listing MK4/XL variants, extruder counts, and build volumes
resource: agentmemory://observation/obs_mv2qg9se_a92b86c098dd
tags: ["Prusa printer profiles", "3D printer bed dimensions", "extruder count / multi-material (MMU3)", "JSON model catalog parsing", "commandrun"]
timestamp: 2026-10-10T18:33:44.074822+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 3
confidence: 1
---
# Summary

Extracted Prusa MK4/MK4S and XL/XL+ printer model metadata from /tmp/ps_models.json to compare variants, extruder counts, and build volumes. Confirms MK series at 250x210x220 mm with 1 extruder (including MMU3 variants), and XL/XL+ at 360x360x360 mm with 1, 2, or 5 extruders. Useful for validating printer profile selection logic.

## Facts
- Script loads /tmp/ps_models.json and iterates d['printer_models'], filtering names containing 'MK4' or 'XL'.
- Prusa XL+ (vendor: Prusa Research FFF): 1T variant "Prusa XL+ 0.4 HF" (1 extruder); 2T variant "Prusa XL+ 2T 0.4 HF, 0.4 HF" (2 extruders); 5T variant "Prusa XL+ 5T 0.4 HF x5" (5 extruders). Bed 360.0 x 360.0, max_print_height 360.0.
- Original Prusa MK4: variants "Prusa MK4 0.4" and "Prusa MK4 MMU3 0.4", 1 extruder each, bed 250.0 x 210.0, h 220.0.
- Original Prusa MK4S: variants "Prusa MK4S 0.4 HF" and "Prusa MK4S MMU3 0.4", 1 extruder each, bed 250.0 x 210.0, h 220.0.
- Original Prusa XL: variants "Prusa XL 0.4" (1 extruder), "Prusa XL 2T 0.4, 0.4" (2 extruders), "Prusa XL 5T 0.4 x5" (5 extruders); bed 360.0 x 360.0, h 360.0.
- MMU3 variants report extruders_cnt = 1 (multi-material handled via MMU, not counted as extruders).
- Vendor name for all listed models is "Prusa Research FFF".
- Output shows each printer_profile name mirrors its variant name; exit code 0.

## Concepts
- Prusa printer profiles
- 3D printer bed dimensions
- extruder count / multi-material (MMU3)
- JSON model catalog parsing

## Files
- `/tmp/ps_models.json`

_Importance: 3 · Confidence: 1_
