---
type: CommandRun
title: Searched Hermes agent for Python runpy/exec rewrite patterns
description: Terminal grep for sys.argv rewrite, sitecustomize, .pth imports, and PYTHON env
resource: agentmemory://observation/obs_muupw7a9_3280a0641ef4
tags: ["Python import hooks", "runpy exec rewrite", ".pth files", "sitecustomize", "HERMES_PYTHON", "commandrun"]
timestamp: 2026-10-05T03:55:58.302009+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A terminal command was run to investigate Python startup/import hook mechanisms in the Hermes agent. It grepped for runpy/exec sys.argv rewrite patterns, checked for sitecustomize/usercustomize files, scanned .pth files for import lines, and inspected Python-related environment variables. Several files matched the rewrite pattern, editable install .pth files were found with imports, and HERMES_PYTHON/HERMES_PYTHON_SRC_ROOT are set, indicating a custom Python runtime is in use.

## Facts
- Command searched /Users/davec/.hermes/hermes-agent for sys.argv=['-c'] or import sys, runpy patterns
- Matches found in .hermes-runtime/python/generation-1785849147-68211-7e500cd2/cpython-3.11.15-macos-aarch64-none/lib/python3.11/idlelib/pyshell.py
- Matches found in hermes_cli/venv_sync.py
- Matches found in gateway/status.py
- No sitecustomize.py or usercustomize.py found in checked site-packages paths
- .pth files with import lines: __editable__.hermes_agent-0.20.0.pth, _virtualenv.pth, distutils-precedence.pth
- HERMES_PYTHON=/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3
- HERMES_PYTHON_SRC_ROOT=/Users/davec/.hermes/hermes-agent

## Concepts
- Python import hooks
- runpy exec rewrite
- .pth files
- sitecustomize
- HERMES_PYTHON

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes-runtime/python/generation-1785849147-68211-7e500cd2/cpython-3.11.15-macos-aarch64-none/lib/python3.11/idlelib/pyshell.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/venv_sync.py`
- `/Users/davec/.hermes/hermes-agent/gateway/status.py`
- `/Users/davec/.venv/lib/python3.13/site-packages/__editable__.hermes_agent-0.20.0.pth`
- `/Users/davec/.venv/lib/python3.13/site-packages/_virtualenv.pth`
- `/Users/davec/.venv/lib/python3.13/site-packages/distutils-precedence.pth`

_Importance: 5 · Confidence: 1_
