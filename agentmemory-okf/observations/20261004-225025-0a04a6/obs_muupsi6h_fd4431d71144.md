---
type: CommandRun
title: Python site-packages .pth and env inspection
description: Searched for PYTHON env vars and editable install .pth files across three venvs
resource: agentmemory://observation/obs_muupsi6h_fd4431d71144
tags: ["Python .pth files", "editable installs", "site-packages", "virtualenv", "Python path configuration", "hermes_agent", "commandrun"]
timestamp: 2026-10-05T03:53:05.798392+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

A diagnostic shell command inspected Python environment variables and site-packages .pth files across three virtual environments. It confirmed no PYTHON* env vars are set and located editable-install .pth files for hermes_agent versions 0.20.0 and 0.21.5 in two separate venvs, while the third venv lacks an editable install pth. The .pth file contents did not contain runpy or sys.argv references.

## Facts
- No PYTHON* environment variables are set in the current shell
- /Users/davec/.venv/lib/python3.13/site-packages contains __editable__.hermes_agent-0.20.0.pth
- /Users/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages contains __editable__.hermes_agent-0.21.5.pth
- /Users/davec/hermes-webui/.venv/lib/python3.11/site-packages has no editable-install .pth file, only _distutils_hack and distutils-precedence.pth
- Grep of __editable__.hermes_agent-0.20.0.pth for "runpy" or "sys.argv" returned no matches

## Concepts
- Python .pth files
- editable installs
- site-packages
- virtualenv
- Python path configuration
- hermes_agent

## Files
- `/Users/davec/.venv/lib/python3.13/site-packages/__editable__.hermes_agent-0.20.0.pth`
- `/Users/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/__editable__.hermes_agent-0.21.5.pth`

_Importance: 4 · Confidence: 1_
