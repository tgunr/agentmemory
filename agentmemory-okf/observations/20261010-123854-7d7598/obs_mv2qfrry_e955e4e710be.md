---
type: discovery
title: Inspect PrusaSlicer preset directories
description: Listing user and local printer/filament presets
resource: agentmemory://observation/obs_mv2qfrry_e955e4e710be
tags: ["preset management", "PrusaSlicer configuration", "YAML presets", "discovery"]
timestamp: 2026-10-10T18:33:20.731713+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 3
confidence: 1
---
# Summary

The command listed the contents of the PrusaSlicer user and local preset directories. This identifies the file structure and naming conventions for printer and filament presets used by the application.

## Facts
- User presets are located in ~/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/
- Found printer presets: printer-Original Prusa XL - %T .6.yaml, printer-Original Prusa XL 5T .6.yaml
- Local presets directory contains filament presets (e.g., preset-filament-ABS-...) and a PrusaResearch.manifest

## Concepts
- preset management
- PrusaSlicer configuration
- YAML presets

## Files
- `~/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL - %T .6.yaml`
- `~/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL 5T .6.yaml`

_Importance: 3 · Confidence: 1_
