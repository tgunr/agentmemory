---
type: CommandRun
title: Hermes cua-driver install and PrusaSlicer directory inspection
description: Installed cua-driver 0.21.0 and listed PrusaSlicer3-dev support files
resource: agentmemory://observation/obs_mv2onjdo_07fd02a46d55
tags: ["Hermes PM", "cua-driver", "macOS permissions", "PrusaSlicer", "3MF file format", "commandrun"]
timestamp: 2026-10-10T17:43:23.864337+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

The Hermes computer-use driver was installed successfully at version 0.21.0, with instructions to grant macOS Accessibility and Screen Recording permissions. The PrusaSlicer3-dev application support directory was listed, showing various runtime directories and a 9MB backup 3MF project file. No 3D print files are currently held open by process 80316.

## Facts
- cua-driver version 0.21.0 installed via Hermes PM
- macOS Accessibility and Screen Recording permissions required for CuaDriver.app
- PrusaSlicer3-dev support directory: /Users/davec/Library/Application Support/PrusaSlicer3-dev/
- backup_projects contains em54fk_mlccx8_unnamed_project.3mf (9,133,185 bytes)
- No .3mf, .stl, .gcode, or .ini files open by PID 80316 per lsof

## Concepts
- Hermes PM
- cua-driver
- macOS permissions
- PrusaSlicer
- 3MF file format

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/backup_projects/em54fk_mlccx8_unnamed_project.3mf`

_Importance: 5 · Confidence: 1_
