---
type: CommandRun
title: Inspect claude_to_okf.py argument parsing and main loop
description: ~/.hermes/scripts/claude_to_okf.py
resource: agentmemory://observation/obs_mtj69nb6_9a0bc71fb20d
tags: ["CLI argument parsing (argparse)", "conversation import script", "manifest deduplication", "commandrun"]
timestamp: 2026-09-01T21:21:23.006953+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 3
confidence: 1
---
# Summary

The agent inspected ~/.hermes/scripts/claude_to_okf.py using sed and grep to understand its CLI interface and main import loop. The script reads conversation and project JSON files, skips already-imported IDs via a manifest, and writes results to an output directory, supporting export directory, output path, dry-run, and record limit arguments.

## Facts
- Script loads projects from *.json files in proj_dir and warns on parse failures
- Skips conversation IDs already present in the manifest via imported_ids(load_manifest())
- Creates output directory with os.makedirs(args.out, exist_ok=True)
- Main loop iterates over convs and breaks when args.limit is reached
- CLI args defined: export_dir (positional), --out (default DEFAULT_OUT), --dry-run (store_true), --limit (type=int, default 0)
- add_argument calls located at lines 259-262

## Concepts
- CLI argument parsing (argparse)
- conversation import script
- manifest deduplication

## Files
- `~/.hermes/scripts/claude_to_okf.py`

_Importance: 3 · Confidence: 1_
