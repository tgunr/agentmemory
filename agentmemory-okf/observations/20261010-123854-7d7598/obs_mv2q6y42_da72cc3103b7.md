---
type: CommandRun
title: PrusaSlicer CLI help reveals config and slicing flags
description: Ran PrusaSlicer --help and filtered for export-config, load, slice, datadir options
resource: agentmemory://observation/obs_mv2q6y42_da72cc3103b7
tags: ["PrusaSlicer CLI", "command-line slicing", "配置预设加载", "commandrun"]
timestamp: 2026-10-10T18:26:29.039425+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

Executed PrusaSlicer --help and grepped for configuration and slicing-related flags. The output confirms a CLI interface for loading presets (--load, --printer-profile), inspecting models (--info, --query-printer-models), slicing and exporting (--slice), managing settings directories (--datadir), and exporting config schema (--export-config-schema), which is relevant for automating PrusaSlicer workflows.

## Facts
- PrusaSlicer 3.0.0-alpha12 binary at /Applications/PrusaSlicer-3.0.0-alpha12.app/Contents/MacOS/PrusaSlicer
- --load FILE loads configuration from a specified JSON file (filaments or sla_material presets depending on printer)
- --printer-profile ABCD sets the printer preset used for slicing
- --info writes information about the model to the console
- -s/--slice slices the model and exports the result; FFF or SLA technology determined by printer profile
- --export-config-schema FILE exports configuration schema to JSON
- --datadir ABCD loads and stores settings at the given directory
- --query-printer-models gets list of installed printer models (FFF and SLA)

## Concepts
- PrusaSlicer CLI
- command-line slicing
- 配置预设加载

## Files
- `/Applications/PrusaSlicer-3.0.0-alpha12.app/Contents/MacOS/PrusaSlicer`

_Importance: 5 · Confidence: 1_
