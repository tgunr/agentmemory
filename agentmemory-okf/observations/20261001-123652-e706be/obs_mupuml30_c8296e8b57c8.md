---
type: FileRead
title: ImgTagPlus CLI menu and argument parser source
description: Read lines 189-279 of cli.py showing interactive menu and argparse setup
resource: agentmemory://observation/obs_mupuml30_c8296e8b57c8
tags: ["CLI menu system", "argparse", "headless tagging", "server daemon management", "Web UI Manager", "fileread"]
timestamp: 2026-10-01T18:09:36.826089+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read a section of the imgtagplus CLI module revealing its interactive menu and argument parser. The menu delegates headless tagging to the same argparse-based run path used by command-line mode, ensuring consistency. Server management and headless tagging are the two primary operational modes exposed through both interactive and CLI interfaces.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
- Interactive menu options 1-4 manage server daemon (start/stop/restart with ffsa flag)
- Menu option 5 runs headless tagging by constructing argparse.Namespace with default threshold=0.25, max_tags=20, recursive=True, continue_on_error=True
- Headless tagging reuses imgtagplus.app.run(args) to keep menu and argparse modes in sync
- build_parser() defines program "imgtagplus" — Local AI image tagger and Web UI Manager
- CLI flags include --start-server, --stop-server, --restart-server, --ffsa/--full-file-system-access, --sandbox (default True)

## Concepts
- CLI menu system
- argparse
- headless tagging
- server daemon management
- Web UI Manager

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
