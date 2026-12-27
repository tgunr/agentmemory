---
type: CommandRun
title: Debugged Python venv .pth and import setup for imgtagplus
description: Ran ls, lsof, and python -S import check in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_mwz9pg8s_73fe9694c2a1
tags: ["Python virtual environment", ".pth files", "editable install", "python -S isolated mode", "commandrun"]
timestamp: 2026-11-27T17:41:05.020692+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

Diagnostic shell commands were executed to inspect the virtual environment lock state, .pth files, and whether imgtagplus imports with isolated mode (-S). No .lock file exists, an editable-install .pth file is present, and the direct sys.path import succeeded, confirming the package is importable from the project source directory.

## Facts
- Task ID: 20261005_021022_78c10e; tool call ID: call-c7bdf6a6-c0da-4d4e-ae49-0e75e79e2479
- .venv/.lock does not exist (ls: No such file or directory)
- Two .pth files present: __editable__.imgtagplus-1.0.0.pth and distutils-precedence.pth
- python -S -c import of /Users/davec/Desktop/DXF/imgtagplus/imgtagplus printed 'ok' with exit code 0
- Command was flagged for script execution via -c and auto-approved by saved 'always' approval

## Concepts
- Python virtual environment
- .pth files
- editable install
- python -S isolated mode

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/.lock`
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/lib/python3.14/site-packages/__editable__.imgtagplus-1.0.0.pth`
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/lib/python3.14/site-packages/distutils-precedence.pth`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus`

_Importance: 4 · Confidence: 1_
