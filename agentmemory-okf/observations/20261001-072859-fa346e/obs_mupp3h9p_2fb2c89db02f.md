---
type: CommandRun
title: PrusaSlicer CLI help output extracted
description: Explored command-line options of PrusaSlicer 3.0.0-alpha11 on macOS
resource: agentmemory://observation/obs_mupp3h9p_2fb2c89db02f
tags: ["CLI tool exploration", "3D printing slicer automation", "PrusaSlicer", "commandrun"]
timestamp: 2026-10-01T15:34:47.337870+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

Ran PrusaSlicer's --help command piped through sed to extract lines 40-120, revealing the tool's command-line interface for headless slicing, model transformation, profile querying, and configuration management. This matters for automating 3D print preparation workflows without the GUI.

## Facts
- PrusaSlicer 3.0.0-alpha11 is installed at /Applications/PrusaSlicer-3.0.0-alpha11.app/Contents/MacOS/PrusaSlicer
- CLI supports FFF and SLA printing with separate help flags: --help-fff and --help-sla
- Key operations include --slice, --info, --save, --query-print-tool-filament-profiles, --query-printer-models, --export-config-schema
- Transform operations supported: --align-xy, --center, --cut, --duplicate, --duplicate-grid, --ensure-on-bed, --merge, --rotate-x/y/z, --scale, --scale-to-fit, --split
- Logging levels via --loglevel: 0=fatal, 1=error, 2=warning, 3=info, 4=debug, 5=trace
- Configuration directory can be overridden with --datadir option

## Concepts
- CLI tool exploration
- 3D printing slicer automation
- PrusaSlicer

## Files
- `/Applications/PrusaSlicer-3.0.0-alpha11.app/Contents/MacOS/PrusaSlicer`

_Importance: 3 · Confidence: 1_
