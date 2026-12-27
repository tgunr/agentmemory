---
type: CommandRun
title: tui_gateway package not found in venv
description: Checked for methods_tools.py in Python virtual environment
resource: agentmemory://observation/obs_mt38y62k_0e3ad37c4be8
tags: ["Python virtual environment", "package verification", "tui_gateway", "commandrun"]
timestamp: 2026-08-21T17:52:07.480167+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

A terminal command verified the existence of the tui_gateway package's methods_tools.py file within a Python 3.11 virtual environment, but both the file line count and directory listing returned empty, indicating the package is not installed at that path or the path is incorrect.

## Facts
- Command: cat methods_tools.py 2>/dev/null \| wc -l; ls -la tui_gateway/ 2>/dev/null \| head -10
- Output: "0\n---" — file has 0 lines, directory listing empty
- Exit code: 0, error: null
- Path checked: /Users/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/tui_gateway/
- stderr suppressed with 2>/dev/null, masking missing file/directory errors

## Concepts
- Python virtual environment
- package verification
- tui_gateway

## Files
- `/Users/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/tui_gateway/methods_tools.py`

_Importance: 2 · Confidence: 1_
