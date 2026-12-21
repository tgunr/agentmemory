---
type: CommandRun
title: Checked CLI entry points for convert_streaming vs convert.py
description: Ran in /Users/davec/MCP_Local/turboquant-mlx-work using project venv python
resource: agentmemory://observation/obs_mt94xfqw_6e03dd838d8b
tags: ["CLI entry point", "argparse", "Python module __main__", "commandrun"]
timestamp: 2026-08-25T20:46:11.956977+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 4
confidence: 1
---
# Summary

Investigated whether turboquant_mlx.convert_streaming exposes a CLI/__main__ entry point. The module lacks __main__, main, and argparse entirely, while convert.py has a full argparse-based CLI with add_argument calls spanning lines 131-179, confirming convert.py is the CLI entry point.

## Facts
- turboquant_mlx.convert_streaming module has no __main__ or main attribute; dir() shows no names containing 'main' or 'cli'
- convert_streaming.py contains no def main, __main__, argparse, argument_parser, or add_argument
- convert.py contains argparse add_argument calls at lines 131, 136, 141, 146, 151, 157, 162, 167, 173, 179
- CLI entry point exists in convert.py, not in convert_streaming.py

## Concepts
- CLI entry point
- argparse
- Python module __main__

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/convert_streaming.py`
- `/Users/davec/MCP_Local/turboquant-mlx/convert.py`

_Importance: 4 · Confidence: 1_
