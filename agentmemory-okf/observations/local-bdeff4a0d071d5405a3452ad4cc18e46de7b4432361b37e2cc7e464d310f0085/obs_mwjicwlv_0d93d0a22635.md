---
type: FileRead
title: Read PrusaSlicer user presets
description: Inspecting print and filament YAML configurations
resource: agentmemory://observation/obs_mwjicwlv_0d93d0a22635
tags: ["YAML presets", "conditional logic", "preset inheritance", "PrusaSlicer configuration", "fileread"]
timestamp: 2026-11-16T16:58:57.424577+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 3
confidence: 1
---
# Summary

The user inspected two specific YAML preset files in the PrusaSlicer user directory. This was done to examine the inheritance structure and conditional logic applied to print and filament settings.

## Facts
- Print preset '0.20mm - No Wipe' (ID: 33ac5a5a...) inherits from pTO9iQGcT1OXyPHuIM1wMw
- Print preset disables wipe_tower and sets bed_temperature_extruder: 1
- Filament preset 'Generic PETG - 230' (ID: ae9d5b36...) inherits from 'Generic PETG'
- Filament preset sets temperature and first_layer_temperature to 230
- Presets use complex conditional logic based on printer model (XL), nozzle diameter (0.6), and tool count

## Concepts
- YAML presets
- conditional logic
- preset inheritance
- PrusaSlicer configuration

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/print-0.20mm - No Wipe.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/filament-Generic PETG - 230.yaml`

_Importance: 3 · Confidence: 1_
