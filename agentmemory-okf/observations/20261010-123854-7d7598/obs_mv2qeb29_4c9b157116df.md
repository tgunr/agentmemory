---
type: discovery
title: Inspect PrusaSlicer 3mf project metadata
description: Analyzing autosave and stack export files via Python script
resource: agentmemory://observation/obs_mv2qeb29_4c9b157116df
tags: ["3mf file structure", "PrusaSlicer project metadata", "hardware configuration (hw_config)", "printer settings", "discovery"]
timestamp: 2026-10-10T18:32:12.415071+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

The script parsed the internal JSON metadata within two .3mf files (an autosave and a specific 'stack' export). It compared hardware configurations, tool counts, and printer settings to verify differences between the native baseline and the XL export.

## Facts
- Autosave file: /Users/davec/Library/Application Support/PrusaSlicer3-dev/backup_projects/xwx27s_72g2so_unnamed_project.3mf
- Autosave hardware config: Prusa XL 5T (model: XL) with 5 tools
- Autosave printer model: XL5IS with a 360x360 bed
- Stack export file: /tmp/ps_probe/stack_v3.3mf
- Stack hardware config: Prusa XL 5T 0.6 (different nozzle size than autosave)
- Stack contains 1 object and a 3D model size of ~114MB

## Concepts
- 3mf file structure
- PrusaSlicer project metadata
- hardware configuration (hw_config)
- printer settings

## Files
- `/tmp/ps_probe/stack_v3.3mf`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/backup_projects/xwx27s_72g2so_unnamed_project.3mf`

_Importance: 5 · Confidence: 1_
