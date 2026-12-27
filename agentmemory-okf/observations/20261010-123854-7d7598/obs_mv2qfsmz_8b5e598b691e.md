---
type: CommandRun
title: Queried PrusaSlicer printer models via CLI
description: Ran PrusaSlicer 3.0.0-alpha12 with --query-printer-models and parsed /tmp/ps_models.json
resource: agentmemory://observation/obs_mv2qfsmz_8b5e598b691e
tags: ["PrusaSlicer CLI", "printer model query", "FFF printer profiles", "JSON output parsing", "commandrun"]
timestamp: 2026-10-10T18:33:21.848331+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 4
confidence: 1
---
# Summary

Queried the PrusaSlicer CLI for available printer models and inspected the resulting JSON. The output confirms the API returns a dict of printer_models with variants and profiles, including bed dimensions and extruder counts for FFF printers. A physical printer config load error appeared but did not block the query.

## Facts
- Command used: /Applications/PrusaSlicer-3.0.0-alpha12.app/Contents/MacOS/PrusaSlicer --no-single-instance --query-printer-models --output /tmp/ps_models.json
- Exit code was 0; JSON output is a dict with key "printer_models"
- Each printer model has id, name, technology (FFF), variants (id, name, printer_profiles), vendor_name, vendor_id
- Printer profiles include extruders_cnt, bed type/dimensions/origin/max_print_height
- Sample models observed: Prusa XL+ (360x360x360 mm bed), Prusa CORE One & One+ & One+ (Gen2) (250x220x270 mm bed), Original Prusa MINI
- Non-fatal error: Failed to load Physical Printer Configurations: No such file or directory
- Preset bundle vendor dir: /Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/local/prusa-research-fff/PrusaResearch

## Concepts
- PrusaSlicer CLI
- printer model query
- FFF printer profiles
- JSON output parsing

## Files
- `/tmp/ps_models.json`
- `/Applications/PrusaSlicer-3.0.0-alpha12.app/Contents/MacOS/PrusaSlicer`

_Importance: 4 · Confidence: 1_
