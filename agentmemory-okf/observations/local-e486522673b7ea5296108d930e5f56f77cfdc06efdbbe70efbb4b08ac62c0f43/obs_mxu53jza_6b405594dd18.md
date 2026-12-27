---
type: CommandRun
title: Grep CLI defaults in Hermes OKF scripts
description: Inspected okf_to_agentmemory.py, consolidate_conversations.py, am_to_basic_memory.py
resource: agentmemory://observation/obs_mxu53jza_6b405594dd18
tags: ["OKF conversation bundle", "argparse CLI defaults", "conversation consolidation", "commandrun"]
timestamp: 2026-12-19T08:12:56.422599+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 1
---
# Summary

Ran a terminal grep across three Hermes Python scripts to surface default CLI arguments and data paths. The output confirms OKF bundle outputs live under ~/data/consolidated-okf/bundle with indexed state at ~/data/consolidated-okf/indexed.json, while intermediate Kilo/Hermes bundles default to ~/data/kilo-okf/bundle and ~/data/hermes-okf/bundle respectively.

## Facts
- okf_to_agentmemory.py: DEFAULT_BUNDLE = ~/data/consolidated-okf/bundle; DEFAULT_STATE = ~/data/consolidated-okf/indexed.json; --bundle/--url/--secret/--state/--limit/--sleep defaults exposed via argparse
- consolidate_conversations.py merges Kilo Code + Hermes conversations into one OKF bundle; --out defaults to ~/data/consolidated-okf/bundle; kilo_out defaults to ~/data/kilo-okf/bundle; hermes_out defaults to ~/data/hermes-okf/bundle
- am_to_basic_memory.py: --limit type=int default=0 (max sessions to process, 0=all)
- Command exit_code 0, status ok, duration 159 ms; task_id local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43

## Concepts
- OKF conversation bundle
- argparse CLI defaults
- conversation consolidation

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.hermes/scripts/consolidate_conversations.py`
- `~/.hermes/scripts/am_to_basic_memory.py`

_Importance: 4 · Confidence: 1_
