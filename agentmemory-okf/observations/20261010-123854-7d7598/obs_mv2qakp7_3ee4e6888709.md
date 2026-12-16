---
type: CommandRun
title: PrusaSlicer CLI investigation
description: Querying CLI help and filament profiles
resource: agentmemory://observation/obs_mv2qakp7_3ee4e6888709
tags: ["CLI arguments", "3D printing profiles", "Slicer configuration", "PrusaSlicer", "commandrun"]
timestamp: 2026-10-10T18:29:18.279137+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 4
confidence: 1
---
# Summary

Attempted to inspect PrusaSlicer CLI help and query filament profiles for a specific printer. The printer profile 'Original Prusa XL - 5T Input Shaper 0.6 nozzle' was not recognized, causing the profile query to fail and preventing the JSON output from being created.

## Facts
- PrusaSlicer version: 3.0.0-alpha12
- CLI flags --support-material and --seam-position are available.
- Error: Printer profile 'Original Prusa XL - 5T Input Shaper 0.6 nozzle' not found.
- Error: Physical Printer Configurations failed to load (No such file or directory).
- The command failed to generate /tmp/ps_profiles.json because the profile query failed.

## Concepts
- CLI arguments
- 3D printing profiles
- Slicer configuration
- PrusaSlicer

## Files
- `/Applications/PrusaSlicer-3.0.0-alpha12.app/Contents/MacOS/PrusaSlicer`
- `~/Library/Application Support/PrusaSlicer3-dev/presets`

_Importance: 4 · Confidence: 1_
