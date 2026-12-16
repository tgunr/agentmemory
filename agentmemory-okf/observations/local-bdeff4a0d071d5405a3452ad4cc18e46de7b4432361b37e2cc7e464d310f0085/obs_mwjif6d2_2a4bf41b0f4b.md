---
type: FileRead
title: Inspect PrusaSlicer printer presets
description: Reading YAML configuration for Original Prusa XL 5T and XL variants
resource: agentmemory://observation/obs_mwjif6d2_2a4bf41b0f4b
tags: ["YAML printer presets", "conditional inheritance", "PrusaSlicer configuration", "fileread"]
timestamp: 2026-11-16T17:00:43.377230+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 3
confidence: 1
---
# Summary

The user used sed to inspect the headers of two printer preset YAML files. This reveals the inheritance structure and the conditional logic used to trigger these specific presets for the Original Prusa XL with 0.6mm nozzles.

## Facts
- File 1: /Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL 5T .6.yaml
- File 2: /Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL - %T .6.yaml
- Both presets use a condition checking for nozzle_diameter == 0.6, tool_count > 1, and model == "XL"
- Presets inherit from base_id: tMm/XedsThCqLydJ9dji3w

## Concepts
- YAML printer presets
- conditional inheritance
- PrusaSlicer configuration

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL 5T .6.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL - %T .6.yaml`

_Importance: 3 · Confidence: 1_
