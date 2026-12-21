---
type: CommandRun
title: Quarantined 120 orphaned entry-point scripts from pyenv 3.13.2 bin
description: Cleaned up console scripts left behind by uninstalled packages; pyenv rehash failed
resource: agentmemory://observation/obs_muqoa3xq_a7950521640d
tags: ["pyenv shims", "console script entry points", "quarantine of stale files", "pyenv rehash", "Python virtual environment cleanup", "commandrun"]
timestamp: 2026-10-02T07:59:43.212087+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 6
confidence: 1
---
# Summary

Removed 120 orphaned console-script entry points from the pyenv 3.13.2 bin directory by moving them to a dated quarantine folder, retaining only interpreter, pip, and idle/pydoc core executables. Python 3.13.2 and pip 24.3.1 remained functional after cleanup, but the attempted pyenv rehash step failed because pyenv is not located at ~/.pyenv/bin/pyenv, leaving 140 stale shims in ~/.pyenv/shims that still advertise commands belonging to uninstalled packages.

## Facts
- Moved 120 orphaned package entry-point scripts from $HOME/.pyenv/versions/3.13.2/bin to $HOME/python-backup-20261002/quarantine-console-scripts
- KEEP allowlist: python, python3, python3.13, pythonw, pip, pip3, pip3.13, idle, pydoc, pydoc3, activate/deactivate, Activate/deActivate, nvidia-smi
- Glob skips also preserved activate*, Activate*, deactivate*, and python3.1*
- Remaining files in pyenv bin: idle, pip, pip3, pip3.13, pydoc, pydoc3, python, python3, python3.13, python3.13-config, python3.13-gdb.py
- pythonw and nvidia-smi were in the KEEP list but do not appear in the final listing (absent before the move)
- pyenv rehash failed: /Users/davec/.pyenv/bin/pyenv: No such file or directory — pyenv executable is not at that path (likely /opt/homebrew/bin/pyenv)
- Shim directory still contains 140 stale shims (2to3, alembic, black, blackd, chardetect, coverage, ddgs, demucs, dotenv, edge-tts, ezdxf, f2py, fastapi, ...)
- Interpreters verified healthy: Python 3.13.2; pip 24.3.1 at /Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages/pip
- Command exited 0, duration 4.42s, executed via hermes_tools terminal wrapper

## Concepts
- pyenv shims
- console script entry points
- quarantine of stale files
- pyenv rehash
- Python virtual environment cleanup

## Files
- `/Users/davec/.pyenv/versions/3.13.2/bin`
- `/Users/davec/python-backup-20261002/quarantine-console-scripts`
- `/Users/davec/.pyenv/shims`
- `/Users/davec/.pyenv/bin/pyenv`
- `/Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages/pip`

_Importance: 6 · Confidence: 1_
