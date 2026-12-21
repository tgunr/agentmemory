---
type: CommandRun
title: PrusaSlicer CLI info command fails to find printer profile
description: Ran PrusaSlicer 3.0.0-alpha14 on macOS ARM to inspect a 3MF file with custom datadir
resource: agentmemory://observation/obs_mwjic1ec_12b01828e31d
tags: ["PrusaSlicer CLI", "3D printer slicer profile configuration", "macOS ARM application bundle", "bed geometry loading", "commandrun"]
timestamp: 2026-11-16T16:58:16.976209+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 5
confidence: 1
---
# Summary

PrusaSlicer was invoked via terminal to gather info on a 3MF fidget toy model using a custom development datadir. The run logged OSX/ARM platform detection, missing physical printer configurations, a missing Core One bed STL, and ultimately reported that the requested printer profile 'Original Prusa XL' does not exist in the configured profiles, meaning the intended slicer configuration could not be loaded.

## Facts
- Command used /Applications/PrusaSlicer-3.0.0-alpha14.app/Contents/MacOS/PrusaSlicer with --datadir pointing to /Users/davec/Library/Application Support/PrusaSlicer3-dev
- Requested printer profile 'Original Prusa XL', print profile '0.25mm', material profile 'Generic PETG'
- Target file: /Users/davec/Downloads/spiral-christmas-tree-fidget-toy-and-ornament-model_files/christmas-tree-spiral-fidget-3mf-mw.3mf
- Platform detected as OSXOnArm; physical printer config load failed (no such file or directory)
- Bed geometry load failed: /presets/prusa-research-fff/PrusaResearch/assets/coreone_bed.stl could not be opened
- Final error: Printer profile 'Original Prusa XL' wasn't found; exit code was 0

## Concepts
- PrusaSlicer CLI
- 3D printer slicer profile configuration
- macOS ARM application bundle
- bed geometry loading

## Files
- `/Applications/PrusaSlicer-3.0.0-alpha14.app/Contents/MacOS/PrusaSlicer`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev`
- `/Users/davec/Downloads/spiral-christmas-tree-fidget-toy-and-ornament-model_files/christmas-tree-spiral-fidget-3mf-mw.3mf`

_Importance: 5 · Confidence: 1_
