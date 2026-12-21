---
type: FileRead
title: Read opportunity_scanner __main__.py config CLI entry point
description: /home/davec/.hermes/kanban/workspaces/t_c9a13b5c/opportunity_scanner/__main__.py
resource: agentmemory://observation/obs_mxw1uwry_6cfc84fcb3cb
tags: ["Python __main__ entry point", "CLI module pattern", "config CLI", "fileread"]
timestamp: 2026-12-20T16:17:46.606956+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 3
confidence: 1
---
# Summary

The agent read the __main__.py entry point for the opportunity_scanner package. The file serves as a CLI wrapper that delegates to config.main(), exposed via python -m opportunity_scanner, establishing the package's command-line entry point pattern.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_c9a13b5c/opportunity_scanner/__main__.py
- File is 6 lines, 162 bytes, read successfully in 76ms
- Docstring: python -m opportunity_scanner -> the config CLI
- Imports main from .config and raises SystemExit(main()) under __name__ == "__main__"

## Concepts
- Python __main__ entry point
- CLI module pattern
- config CLI

## Files
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c/opportunity_scanner/__main__.py`

_Importance: 3 · Confidence: 1_
