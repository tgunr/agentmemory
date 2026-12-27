---
type: FileRead
title: Argparse CLI argument definitions in imgtagplus cli.py
description: Lines 280-379 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
resource: agentmemory://observation/obs_mupth6ji_0cba88f1e960
tags: ["argparse", "CLI argument parsing", "image tagger", "web UI management", "fileread"]
timestamp: 2026-10-01T17:37:25.080055+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

The agent read a section of the imgtagplus CLI source file containing argparse argument definitions. The output reveals the command-line interface structure for a local AI image tagger with web UI server management and headless tagging capabilities.

## Facts
- Read lines 280-379 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py via read_file tool
- ArgumentParser uses prog="imgtagplus", RawDescriptionHelpFormatter, and documents interactive menu, server management, and headless tagging usage
- Server management flags: --start-server, --stop-server, --restart-server, --full-file-system-access/--ffsa, --sandbox (default=True), --sandbox-dir
- Headless tagging flags: -i/--input, -r/--recursive, -o/--output-dir
- Model flags: --model-id (default: "clip"), -t/--threshold (default: 0.25), -n/--max-tags (default: 20), --model-dir
- Execution flags: --overwrite, -s/--silent, -c (truncated at line 379)
- Version flag: -V/--version using f"%(prog)s {__version__}"

## Concepts
- argparse
- CLI argument parsing
- image tagger
- web UI management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 3 · Confidence: 1_
