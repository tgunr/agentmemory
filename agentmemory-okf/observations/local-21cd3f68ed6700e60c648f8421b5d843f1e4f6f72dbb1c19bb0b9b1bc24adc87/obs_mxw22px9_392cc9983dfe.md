---
type: FileRead
title: Opportunity scanner collect CLI module
description: Read source code for the new collect subcommand
resource: agentmemory://observation/obs_mxw22px9_392cc9983dfe
tags: ["CLI subcommand", "argparse", "opportunity_scanner collect command", "exit codes", "fileread"]
timestamp: 2026-12-20T16:23:50.973221+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 4
confidence: 1
---
# Summary

The agent read the source code for the opportunity_scanner collect CLI module. This module implements the new collect subcommand, handling source selection, dry-run mode, human-readable result reporting, and item output by integrating with config loading, fetching, state storage, and web collection.

## Facts
- Module implements `python -m opportunity_scanner collect` subcommand with `collect_main(argv)` function using argparse
- Supported flags include --config, --dry-run, --source, and --json
- Exit codes: 0 = at least one source succeeded, 1 = every source failed, 2 = bad config/arguments
- _select_sources filters enabled web sources and validates requested source IDs against config
- _print_human formats CollectResult reports with status, item counters, HTTP status, warnings, errors, and item listings
- Imports from .config, .fetch, .items, .state, and .web modules
- Tool call completed successfully in 94ms, task_id 3eee67bf-4fc3-4fe1-ae29-a918ecec4ac1

## Concepts
- CLI subcommand
- argparse
- opportunity_scanner collect command
- exit codes

## Files
- `opportunity_scanner/collect.py`

_Importance: 4 · Confidence: 1_
