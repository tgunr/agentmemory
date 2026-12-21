---
type: CommandRun
title: PrusaSlicer CLI info command fails on missing profiles
description: Running PrusaSlicer 3.0.0-alpha14 on macOS Arm to inspect a 3MF file
resource: agentmemory://observation/obs_mwjicefe_76a88c87261d
tags: ["PrusaSlicer CLI", "3MF file inspection", "3D printing slicer", "macOS Arm", "commandrun"]
timestamp: 2026-11-16T16:58:33.860495+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 4
confidence: 1
---
# Summary

The user ran the PrusaSlicer CLI to get info on a Christmas tree fidget toy 3MF model using a custom dev datadir and the Original Prusa XL 0.6 profile. The tool logged several errors including missing physical printer configs, a missing bed geometry STL, and an incomplete profile configuration, but still exited with code 0.

## Facts
- Command ran PrusaSlicer 3.0.0-alpha14 with --datadir pointing to PrusaSlicer3-dev and printer profile "Original Prusa XL - 0.6"
- Target file: /Users/davec/Downloads/spiral-christmas-tree-fidget-toy-and-ornament-model_files/christmas-tree-spiral-fidget-3mf-mw.3mf
- Platform detected as OSX on Arm (OSXOnArm)
- Errors logged: failed to load Physical Printer Configurations, missing coreone_bed.stl bed model, and "All of Print/Material/Printer profiles have to be entered"
- Exit code was 0 despite the error messages being logged

## Concepts
- PrusaSlicer CLI
- 3MF file inspection
- 3D printing slicer
- macOS Arm

## Files
- `/tmp/ps-test`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev`
- `/Users/davec/Downloads/spiral-christmas-tree-fidget-toy-and-ornament-model_files/christmas-tree-spiral-fidget-3mf-mw.3mf`

_Importance: 4 · Confidence: 1_
