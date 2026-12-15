---
type: CommandRun
title: Attempted PrusaSlicer profile export
description: Running PrusaSlicer CLI to save a printer profile
resource: agentmemory://observation/obs_mwjidwa5_0b68b07423d5
tags: ["CLI profile export", "PrusaSlicer presets", "printer profile configuration", "commandrun"]
timestamp: 2026-11-16T16:59:43.655287+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 5
confidence: 1
---
# Summary

The user attempted to use PrusaSlicer via CLI to export a specific printer profile to a JSON file. The operation failed because required configuration profiles were missing and there was a failure loading bed geometry STL assets, preventing the profile from being completed and saved.

## Facts
- Command attempted to save profile to /tmp/ps-test/profile.json
- Failed to load Physical Printer Configurations: No such file or directory
- Error loading STL asset: /presets/prusa-research-fff/PrusaResearch/assets/coreone_bed.stl
- PrusaSlicer exited with error: Request is not completed. All of Print/Material/Printer profiles have to be entered
- The resulting file /tmp/ps-test/profile.json was not created

## Concepts
- CLI profile export
- PrusaSlicer presets
- printer profile configuration

## Files
- `/tmp/ps-test/profile.json`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev`

_Importance: 5 · Confidence: 1_
