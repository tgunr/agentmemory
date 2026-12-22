---
type: CommandRun
title: Listed and parsed PrusaSlicer preset YAML files
description: Terminal command find+python3 heredoc scanned preset dir and extracted kind/id/variants
resource: agentmemory://observation/obs_mwjicmj3_f9a889f086ba
tags: ["PrusaSlicer presets", "YAML preset parsing", "プリセット設定", "commandrun"]
timestamp: 2026-11-16T16:58:44.364253+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 4
confidence: 1
---
# Summary

A terminal command located PrusaSlicer user preset YAML files and used a Python YAML parser to print each file's kind, top-level ID, and variant names/IDs. This inventory reveals the preset library structure including multiple Original Prusa XL printer profiles and a Generic PETG filament profile, useful for understanding or migrating slicer configuration.

## Facts
- Command searched ~/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/ for print* and filament* files
- Found 5 preset files: print-0.20mm - No Wipe.yaml, printer-Original Prusa XL 5T .6.yaml, printer-Original Prusa XL - %T .6.yaml, printer-Original Prusa XL - 0.6.yaml, filament-Generic PETG - 230.yaml
- Extracted kinds: print (UUID 33ac5a5a-1f8e-45cd-97ab-52af3c6a400a), printer (UUIDs 7a3b8c10-9f0f-4aa3-b5d9-4adad6ac8a4b, da6f1023-e545-481f-b70e-998999eedfaa, 2f5b4007-3116-44c9-adef-a00ad75609c7), filament (UUID ae9d5b36-f120-42d7-94c9-bceecfc0f2c0)
- Variant UUIDs captured: 8707b79d-b588-4573-8e6f-15601592a4b3, de6b926e-3204-4b15-a975-4e1bd455ac51, 03c23a68-d150-43ed-b087-ba5c5fa64db1, ff64ed26-d5df-4132-b96f-8eed1f1a89f0, 97b0317b-fb94-47d0-8d9d-881de26427ef
- Exit code 0; command was auto-approved via saved 'always' approval after being flagged for script execution via heredoc

## Concepts
- PrusaSlicer presets
- YAML preset parsing
- プリセット設定

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/print-0.20mm - No Wipe.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL 5T .6.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL - %T .6.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/printer-Original Prusa XL - 0.6.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/user/prusa-research-fff/PrusaResearch/filament-Generic PETG - 230.yaml`

_Importance: 4 · Confidence: 1_
