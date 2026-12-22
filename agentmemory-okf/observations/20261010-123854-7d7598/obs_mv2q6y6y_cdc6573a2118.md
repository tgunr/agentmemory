---
type: CommandRun
title: PrusaSlicer3-dev presets inventory reveals XL printer configs
description: Terminal listing of ~/Library/Application Support/PrusaSlicer3-dev/ on macOS user davec
resource: agentmemory://observation/obs_mv2q6y6y_cdc6573a2118
tags: ["PrusaSlicer presets", "Prusa XL printer configuration", "filament presets", "YAML configuration files", "commandrun"]
timestamp: 2026-10-10T18:26:29.143067+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to inspect PrusaSlicer3-dev vendor and presets directories. The vendor path is absent, but user presets include Original Prusa XL printer configurations plus numerous filament and print presets, indicating the dev install uses bundled/user presets rather than a vendor folder.

## Facts
- Vendor directory ~/Library/Application Support/PrusaSlicer3-dev/vendor/ does not exist
- Two XL printer presets found: printer-Original Prusa XL 5T .6.yaml and printer-Original Prusa XL - %T .6.yaml under presets/user/prusa-research-fff/PrusaResearch/
- Multiple filament presets exist under presets/local/prusa-research-fff/PrusaResearch/ for PLA, PETG, PA, PP, FLEX, and common materials
- Other presets found: preset-printer-mk35.yaml and preset-print-common.yaml
- No files matching *XL* were found in the (nonexistent) vendor directory

## Concepts
- PrusaSlicer presets
- Prusa XL printer configuration
- filament presets
- YAML configuration files

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL 5T .6.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL - %T .6.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/local/prusa-research-fff/PrusaResearch/preset-print-common.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/local/prusa-research-fff/PrusaResearch/preset-printer-mk35.yaml`

_Importance: 3 · Confidence: 1_
