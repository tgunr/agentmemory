---
type: CommandRun
title: Inspected PrusaSlicer printer presets and user profiles
description: grep on local XL preset YAML plus Python listing of user printer profiles
resource: agentmemory://observation/obs_mwjic71l_42e7ddb6920b
tags: ["PrusaSlicer presets", "printer profiles", "YAML configuration inheritance", "nozzle diameter variants", "commandrun"]
timestamp: 2026-11-16T16:58:24.291511+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 4
confidence: 1
---
# Summary

Ran a terminal command combining grep and an inline Python script to inspect PrusaSlicer preset files. The grep revealed printer preset inheritance and nozzle-diameter-conditioned default layer heights in the local XL preset, while the Python scan enumerated three user printer profiles with their UUIDs. This matters for understanding how printer configurations and defaults are structured across local and user preset directories.

## Facts
- Grep matched printer preset id `*default_print_XL*` with variants conditioned on tool.nozzle_diameter (0.25→0.12mm, 0.3→0.15mm, 0.4→0.20mm, 0.5→0.20mm)
- Grep matched printer preset id `MCpL27/HRImB8Xc4J9ax+w` (kind: printer) which inherits from `*default_print_XL*` and defines bed_shape and before_layer_gcode for model "XL"
- Three user printer profiles exist under /Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/ with names Original Prusa XL 5T .6, Original Prusa XL - %T .6, Original Prusa XL - 0.6
- Command was flagged for heredoc script execution and auto-approved via a saved 'always' approval

## Concepts
- PrusaSlicer presets
- printer profiles
- YAML configuration inheritance
- nozzle diameter variants

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/local/prusa-research-fff/PrusaResearch/preset-printer-xl.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL 5T .6.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL - %T .6.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL - 0.6.yaml`

_Importance: 4 · Confidence: 1_
