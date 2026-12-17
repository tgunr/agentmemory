---
type: CommandRun
title: Verify Python binary and venv chain
description: Inspecting symlinks and file types for pyenv and .venv
resource: agentmemory://observation/obs_muuq1qwp_7ab6f68105dc
tags: ["python virtual environment", "pyenv", "symlinks", "Mach-O executable", "shell shim", "commandrun"]
timestamp: 2026-10-05T04:00:17.014816+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

The user inspected the symlink chain from the local virtual environment to the pyenv-managed Python binary. Confirmed that the target is a native Mach-O executable rather than a shell shim, ensuring the execution path is direct.

## Facts
- /Users/davec/.venv/bin/python links to /Users/davec/.pyenv/versions/3.13.2/bin/python3.13
- /Users/davec/.pyenv/versions/3.13.2/bin/python3.13 is a Mach-O 64-bit executable (arm64)
- The pyenv binary is a real executable, not a shell shim
- Python version 3.13.2 is installed via pyenv

## Concepts
- python virtual environment
- pyenv
- symlinks
- Mach-O executable
- shell shim

## Files
- `/Users/davec/.venv/bin/python`
- `/Users/davec/.pyenv/versions/3.13.2/bin/python3.13`

_Importance: 4 · Confidence: 1_
