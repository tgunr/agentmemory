---
type: FileRead
title: Read PrusaSlicer Original Prusa XL 0.6mm printer presets
description: Inspected two PrusaSlicer3-dev user preset YAML files for the Original Prusa XL with 0.6 mm nozzle
resource: agentmemory://observation/obs_mv2qgrph_ebf33a2a457c
tags: ["PrusaSlicer", "printer presets", "YAML configuration", "multi-tool 3D printer", "nozzle variants", "preset inheritance", "fileread"]
timestamp: 2026-10-10T18:34:07.298072+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 2
confidence: 1
---
# Summary

Inspected two PrusaSlicer3-dev printer preset YAML files for the Original Prusa XL with a 0.6 mm nozzle. Both define multi-tool XL variants that share a common base preset via unconditional inheritance. This establishes their IDs and inheritance structure for later slicing or configuration work.

## Facts
- Ran cat on two PrusaSlicer3-dev user preset YAML files; exit code 0 with no errors
- First path: /Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL 5T .6.yaml
- Second path: /Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL - %T .6.yaml
- Both files define kind: printer variants with condition nozzle_diameter == 0.6, tool_count > 1, printer.model == XL, and not (tool_count == 1)
- Original Prusa XL 5T .6: printer id 7a3b8c10-9f0f-4aa3-b5d9-4adad6ac8a4b, variant id de6b926e-3204-4b15-a975-4e1bd455ac51
- Original Prusa XL - %T .6: printer id da6f1023-e545-481f-b70e-998999eedfaa, variant id 03c23a68-d150-43ed-b087-ba5c5fa64db1
- Both variants unconditionally inherit from base tMm/XedsThCqLydJ9dji3w with based_root_id MCpL27/HRImB8Xc4J9ax+w

## Concepts
- PrusaSlicer
- printer presets
- YAML configuration
- multi-tool 3D printer
- nozzle variants
- preset inheritance

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL 5T .6.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL - %T .6.yaml`

_Importance: 2 · Confidence: 1_
