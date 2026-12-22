---
type: CommandRun
title: Inspected PrusaSlicer project JSON for printer and print settings
description: Ran Python to extract preset, project_settings, and print_settings from /tmp/ps_alpha12/PrusaSlicer3_project.json
resource: agentmemory://observation/obs_mv2oqfku_c3f616f86553
tags: ["PrusaSlicer project config", "3D printer print settings", "Prusa MK4 0.4 profile", "commandrun"]
timestamp: 2026-10-10T17:45:38.902223+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 3
confidence: 1
---
# Summary

Executed a Python one-liner to load and print key sections of a PrusaSlicer 3MF project JSON. The output confirmed the printer profile is Prusa MK4 0.4 with PLA on a 0.4 mm nozzle, and revealed print settings such as enforcers-only support material at threshold 40, disabled ironing, and 45-degree fill angle. This information documents the active slicer configuration for context or downstream processing.

## Facts
- Hardware config: Prusa MK4 0.4, base_model MK4, repo_id prusa-research-fff, repo_version 1.0.17, technology fff, tool_count 1
- Tool 0: nozzle_diameter 0.4, nozzle_high_flow false, material type PLA, id 7pAnwBrTSPG+TH3iRrQTkQ
- project_settings: extruder_colour #FF8000, wiping_volumes_use_custom_matrix false
- print_settings: support_material enforcers_only, support_material_threshold 40, support_material_enforce_layers 0, ironing False, fuzzy_skin none, fill_angle 45.0, top_fill_pattern monotoniclin
- Source file: /tmp/ps_alpha12/PrusaSlicer3_project.json

## Concepts
- PrusaSlicer project config
- 3D printer print settings
- Prusa MK4 0.4 profile

## Files
- `/tmp/ps_alpha12/PrusaSlicer3_project.json`

_Importance: 3 · Confidence: 1_
