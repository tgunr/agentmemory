---
type: FileRead
title: opportunity_scanner CLI module (__main__.py)
description: Python -m entry point with config validation and classify subcommand
resource: agentmemory://observation/obs_mxw29kpm_eab5fafa986c
tags: ["Python CLI", "argparse", "JSONL classification", "opportunity scanner", "model client abstraction", "fileread"]
timestamp: 2026-12-20T16:29:10.810441+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

Observed the CLI module for the opportunity_scanner package, which implements the python -m opportunity_scanner command. The classify subcommand reads normalized JSONL items, scores them via a selectable model client, and emits ranked leads with optional debug and JSON summary output.

## Facts
- Defines two entry points under python -m opportunity_scanner: config validation (backwards compat) and classify subcommand
- classify_main uses argparse with --input, --output, --config, --threshold (default 40), --prompt-version (default v1), --offline, --limit, --now, --debug, --json
- Selects HeuristicModelClient when --offline is set, otherwise HermesModelClient
- Loads config via load_config or falls back to _default_config() using CORE_TOPICS and placeholder web source
- Returns exit code 2 on ConfigError or missing input file
- Parses --now as ISO-8601 timestamp, defaulting to UTC if naive

## Concepts
- Python CLI
- argparse
- JSONL classification
- opportunity scanner
- model client abstraction

## Files
- `opportunity_scanner/__main__.py`

_Importance: 5 · Confidence: 1_
