---
type: discovery
title: Inspect Python Virtual Environments
description: Analyzing pyvenv.cfg and python symlinks for multiple venvs
resource: agentmemory://observation/obs_muupyeiw_cb7fb0d9206c
tags: ["python virtual environment", "pyvenv.cfg", "uv package manager", "pyenv", "python symlinks", "discovery"]
timestamp: 2026-10-05T03:57:40.996593+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 3
confidence: 1
---
# Summary

The user executed a loop to inspect the configuration and symlink structure of three different Python virtual environments. This helps identify the specific Python versions and managers (pyenv, uv, hermes-runtime) used across the system.

## Facts
- /Users/davec/.venv uses Python 3.13.2 via pyenv
- /Users/davec/hermes-webui/.venv uses Python 3.11.11 managed by uv
- /Users/davec/.hermes/hermes-agent/venv uses Python 3.11 managed by uv/hermes-runtime

## Concepts
- python virtual environment
- pyvenv.cfg
- uv package manager
- pyenv
- python symlinks

## Files
- `/Users/davec/.venv/pyvenv.cfg`
- `/Users/davec/hermes-webui/.venv/pyvenv.cfg`
- `/Users/davec/.hermes/hermes-agent/venv/pyvenv.cfg`

_Importance: 3 · Confidence: 1_
