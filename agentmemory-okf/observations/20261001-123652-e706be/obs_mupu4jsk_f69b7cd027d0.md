---
type: FileRead
title: Read imgtagplus CLI argument definitions
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py lines 293-377
resource: agentmemory://observation/obs_mupu4jsk_f69b7cd027d0
tags: ["argparse CLI", "command-line arguments", "imgtagplus", "Web UI server", "sandbox mode", "fileread"]
timestamp: 2026-10-01T17:55:35.344184+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read a section of the imgtagplus CLI argument parser covering lines 293-377 of cli.py. The section defines command-line arguments for Web UI server management, input/output paths, AI model configuration, and execution modes. This reveals the CLI's configurable options including sandbox defaults, model defaults, and confidence thresholds.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
- Read lines 293-377 of 462 total lines; file size 16634 bytes
- Version argument: -V/--version using __version__
- Server management args: --start-server, --stop-server, --restart-server, --full-file-system-access/--ffsa, --sandbox (default True), --sandbox-dir
- I/O args: -i/--input (Path), -r/--recursive (default False), -o/--output-dir (Path)
- Model/tagging args: --model-id (default 'clip'), -t/--threshold float (default 0.25), -n/--max-tags int (default 20), --model-dir (Path)
- Execution mode args: --overwrite (default False), -s/--silent (default False)
- Read truncated; hint suggests offset=378 to continue

## Concepts
- argparse CLI
- command-line arguments
- imgtagplus
- Web UI server
- sandbox mode

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
