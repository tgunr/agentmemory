---
type: CommandRun
title: Run PrusaSlicer CLI with specific profiles
description: Attempting to slice a 3MF file using predefined profiles
resource: agentmemory://observation/obs_mwjid3cc_37d5bce4847c
tags: ["CLI slicing", "PrusaSlicer profiles", "preset bundles", "STL asset loading", "commandrun"]
timestamp: 2026-11-16T16:59:06.151828+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 5
confidence: 1
---
# Summary

The user attempted to run PrusaSlicer via CLI to process a 3MF file with specific printer and material profiles. The execution failed because the requested printer profile could not be located and several asset files (STL) failed to load from the preset directory.

## Facts
- Command executed: PrusaSlicer --datadir "/Users/davec/Library/Application Support/PrusaSlicer3-dev" --printer-profile "Original Prusa XL - 0.6"
- Error: Physical Printer Configurations failed to load (No such file or directory)
- Error: Failed to open asset /presets/prusa-research-fff/PrusaResearch/assets/coreone_bed.stl
- Error: Printer profile 'Original Prusa XL - 0.6' was not found

## Concepts
- CLI slicing
- PrusaSlicer profiles
- preset bundles
- STL asset loading

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev`
- `/Users/davec/Downloads/spiral-christmas-tree-fidget-toy-and-ornament-model_files/christmas-tree-spiral-fidget-3mf-mw.3mf`

_Importance: 5 · Confidence: 1_
