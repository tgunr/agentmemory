---
type: CommandRun
title: model_edit.py --help fails with ValueError
description: Ran python3 /Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py --help
resource: agentmemory://observation/obs_mtamajr5_1cbaf5b4b5e1
tags: ["Python CLI argument parsing", "sys.argv unpacking", "shell fallback masking exit codes", "commandrun"]
timestamp: 2026-08-26T21:40:03.326997+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 4
confidence: 1
---
# Summary

Attempting to get help from model_edit.py by passing --help failed because the script requires exactly 5 positional arguments and does not support a --help flag. The shell || fallback masked the real exit code, reporting 0 even though the Python script crashed, so the failure must be confirmed by running the command without the fallback.

## Facts
- Script path: /Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py
- Error at line 14: ValueError: not enough values to unpack (expected 5, got 1)
- Script unpacks sys.argv[1:6] expecting exactly 5 positional arguments; --help supplied only 1
- Script does not handle --help flag
- exit_code 0 came from the || echo "NO HELP" fallback, not from the Python command itself
- Hint: treat run as FAILED until re-run bare to get real exit code

## Concepts
- Python CLI argument parsing
- sys.argv unpacking
- shell fallback masking exit codes

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`

_Importance: 4 · Confidence: 1_
