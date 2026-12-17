---
type: CommandRun
title: PrusaSlicer CLI execution failure
description: Attempting to load a 3MF file with specific profiles via terminal
resource: agentmemory://observation/obs_mwjifdzs_977d54aa4cae
tags: ["CLI profile loading", "PrusaSlicer presets", "STL asset loading", "macOS ARM architecture", "commandrun"]
timestamp: 2026-11-16T17:00:53.265904+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 5
confidence: 1
---
# Summary

The attempt to run PrusaSlicer via CLI to process a 3MF file failed because the requested printer profile could not be located. Additionally, there are errors regarding missing asset files (STL) and physical printer configuration directories.

## Facts
- Platform: OSX (OSXOnArm)
- Command failed to find the specified printer profile: 'Original Prusa XL 5T .6'
- Error loading STL: /presets/prusa-research-fff/PrusaResearch/assets/coreone_bed.stl
- Failed to load Physical Printer Configurations due to missing directory/files

## Concepts
- CLI profile loading
- PrusaSlicer presets
- STL asset loading
- macOS ARM architecture

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev`
- `/Users/davec/Downloads/spiral-christmas-tree-fidget-toy-and-ornament-model_files/christmas-tree-spiral-fidget-3mf-mw.3mf`

_Importance: 5 · Confidence: 1_
