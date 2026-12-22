---
type: FileRead
title: CLI argument parser and menu in cli.py
description: Read lines 261-359 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
resource: agentmemory://observation/obs_mupucpwh_b9f016a60a65
tags: ["argparse CLI", "image tagging", "Web UI server management", "fileread"]
timestamp: 2026-10-01T18:01:56.511368+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 2
confidence: 1
---
# Summary

Read a section of the CLI module showing the end of an interactive menu and the argparse definition for imgtagplus, covering server management, image input/output, and model tagging options. This establishes the command-line interface surface for the local AI image tagger.

## Facts
- Read lines 261-359 (offset 261, limit 165) of cli.py; output truncated at line 359
- Interactive menu calls imgtagplus.app.run with model_id and output_dir, then waits for Enter
- build_parser() defines argparse with prog="imgtagplus" and RawDescriptionHelpFormatter
- Server flags: --start-server, --stop-server, --restart-server, --full-file-system-access/--ffsa, --sandbox (default True), --sandbox-dir
- Headless I/O flags: -i/--input, -r/--recursive, -o/--output-dir
- Model/tagging flags: --model-id (default "clip"), -t/--threshold (default 0.25), -n/--max-tags (default 20)

## Concepts
- argparse CLI
- image tagging
- Web UI server management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 2 · Confidence: 1_
