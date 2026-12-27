---
type: file_write
title: Create fix_quick_commands.py script for Hermes profiles
description: Python script to fix invalid quick_command types and missing commands across Hermes profiles
resource: agentmemory://observation/obs_mt4ipvjo_d1588af3a0be
tags: ["quick command configuration", "Hermes profiles config.yaml", "type: slash to type: exec migration", "file_write"]
timestamp: 2026-08-22T15:13:22.930017+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A Python fix script was created to correct invalid quick_command configurations across all Hermes profiles. The script addresses route commands using unsupported type: slash (changed to type: exec) and missing classify/optimize commands in named profiles. It performs text-level edits on YAML files to preserve formatting rather than re-dumping YAML.

## Facts
- Script written to /tmp/fix_quick_commands.py (resolved: /private/tmp/fix_quick_commands.py), 3682 bytes
- Targets 9 Hermes profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- Config files at ~/.hermes/profiles/{profile}/config.yaml
- Changes type: slash to type: exec under route block; slash is invalid (only exec and alias supported)
- Inserts classify and optimize quick_command blocks after route block when missing
- Uses targeted text edits (no yaml re-dump) to preserve comments and key order
- lint status: ok, dirs_created: true, verified: true

## Concepts
- quick command configuration
- Hermes profiles config.yaml
- type: slash to type: exec migration

## Files
- `/tmp/fix_quick_commands.py`
- `/private/tmp/fix_quick_commands.py`

_Importance: 5 · Confidence: 1_
