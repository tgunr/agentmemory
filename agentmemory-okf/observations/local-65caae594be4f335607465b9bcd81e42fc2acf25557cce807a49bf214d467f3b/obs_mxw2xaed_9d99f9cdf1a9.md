---
type: FileRead
title: opportunity_scanner CLI module implementation
description: Command-line interface for the opportunity scanner package
resource: agentmemory://observation/obs_mxw2xaed_9d99f9cdf1a9
tags: ["Python CLI", "argparse", "package entry point (__main__)", "configuration loading", "source selection", "fileread"]
timestamp: 2026-12-20T16:47:37.189373+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 5
confidence: 1
---
# Summary

Observed the source code of the opportunity_scanner CLI module, which defines the command-line surface for the package. It implements argparse-based subcommands for configuration validation, data collection, classification, and the daily runner job, with helper functions for config loading, timestamp parsing, and source selection. This matters because it is the primary user-facing entry point and orchestrates calls into the collector, classifier, and pipeline modules.

## Facts
- Module serves as entry point for ``python -m opportunity_scanner`` with subcommands: config validation (backwards compat), ``run --once``, ``collect --config``, and ``classify --input``
- ``_default_config()`` loads config.yaml, config.yml, or config.example.yaml if present; otherwise builds a minimal in-memory config with placeholder web source and CORE_TOPICS
- ``_parse_now()`` parses ISO-8601 timestamps, accepts trailing ``Z``, and defaults naive datetimes to UTC; raises SystemExit on invalid format
- ``run_main()`` delegates to ``.runner.run_main`` for the daily collect/classify/report job
- ``_select_sources()`` filters enabled sources to web type, validates requested source IDs exist, and rejects non-web sources for the web collector
- Imports from sibling modules: .config, .fetch, .items, .model_client, .pipeline, .state, .web

## Concepts
- Python CLI
- argparse
- package entry point (__main__)
- configuration loading
- source selection

_Importance: 5 · Confidence: 1_
