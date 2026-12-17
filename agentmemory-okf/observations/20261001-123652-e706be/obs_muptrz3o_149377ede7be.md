---
type: FileRead
title: Inspect CLI arguments in cli.py
description: Reviewing argparse configuration for imgtagplus
resource: agentmemory://observation/obs_muptrz3o_149377ede7be
tags: ["argparse", "CLI arguments", "sandboxing", "headless mode", "fileread"]
timestamp: 2026-10-01T17:45:48.657008+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

The user read the CLI implementation in cli.py to understand the available command-line arguments. This reveals the tool's capabilities for both interactive server mode and headless batch tagging with specific model and sandbox controls.

## Facts
- CLI supports server management: --start-server, --stop-server, --restart-server
- Includes sandboxing options: --full-file-system-access (--ffsa), --sandbox, --sandbox-dir
- Headless mode arguments: -i/--input, -r/--recursive, -o/--output-dir
- Model parameters: --model-id (default 'clip'), --threshold (default 0.25), --max-tags (default 20), --model-dir
- Execution flags: --overwrite, -s/--silent, -c/--continue-on-error

## Concepts
- argparse
- CLI arguments
- sandboxing
- headless mode

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 3 · Confidence: 1_
