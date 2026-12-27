---
type: FileRead
title: Read opportunity_scanner CLI module
description: Post-tool call observation for reading cli.py
resource: agentmemory://observation/obs_mxw2wc07_a9612c65baae
tags: ["CLI argument parsing", "opportunity scanner", "Python module entry points", "JSONL processing", "cli.py", "fileread"]
timestamp: 2026-12-20T16:46:52.615943+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 2
confidence: 1
---
# Summary

Read the cli.py module for the opportunity_scanner package. The file defines the command-line interface with two entry points under python -m opportunity_scanner, primarily the classify subcommand which reads normalized JSONL items and produces scored leads. It imports config loading, model clients (heuristic and Hermes), and the pipeline run function.

## Facts
- Tool: read_file on /home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/cli.py
- Status: ok, duration 35ms, no error
- Two entry points share python -m opportunity_scanner: config validation (backwards compat) and classify subcommand
- classify_main uses argparse with --input, --output, --config, --threshold (default 40), --prompt-version (default v1), --offline, --limit, --now, --debug, --json
- _default_config checks config.yaml, config.yml, config.example.yaml, else builds minimal in-memory config from CORE_TOPICS
- Imports from .config (CORE_TOPICS, ScannerConfig, load_config, validate), .model_client (HeuristicModelClient, HermesModelClient), .pipeline (run)
- _parse_now parses ISO-8601 timestamps, defaults to UTC if naive

## Concepts
- CLI argument parsing
- opportunity scanner
- Python module entry points
- JSONL processing
- cli.py

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/cli.py`

_Importance: 2 · Confidence: 1_
