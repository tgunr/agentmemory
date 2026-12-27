---
type: FileRead
title: Python interpreter selection logic in bootstrap.py
description: /Users/davec/hermes-webui/bootstrap.py lines 240-318
resource: agentmemory://observation/obs_muurlmyb_437c1ce0ad95
tags: ["Python virtual environment resolution", "dependency validation", "PYTHONPATH manipulation", "Hermes Agent", "WebUI", "fileread"]
timestamp: 2026-10-05T04:43:44.625086+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 7
confidence: 1
---
# Summary

Read bootstrap.py to understand how the Hermes WebUI selects a Python interpreter that can import both WebUI dependencies and the Hermes Agent. The logic checks agent-local venvs first, validates import capability via subprocess, and falls back to creating a local .venv. This matters because an incorrect interpreter causes runtime "AIAgent not available" failures despite a healthy server start.

## Facts
- Code scans for venv/bin/python, venv/Scripts/python.exe, .venv/bin/python, .venv/Scripts/python.exe first in agent_dir, then in REPO_ROOT
- _python_can_run_webui_and_agent() validates an interpreter by importing yaml and AIAgent from run_agent with agent_dir prepended to PYTHONPATH
- ensure_python_has_webui_deps() returns an interpreter capable of running both WebUI and Hermes Agent, preferring agent venv when usable
- Falls back to creating REPO_ROOT/.venv local virtualenv unless HERMES_WEBUI_DISABLE_LOCAL_VENV is set to 1/true/yes/on
- symlinks=True is used when creating venv to avoid SIGABRT on macOS mise/asdf shared-library Python builds that use @executable_path/../lib/libpython3.X.dylib

## Concepts
- Python virtual environment resolution
- dependency validation
- PYTHONPATH manipulation
- Hermes Agent
- WebUI

## Files
- `/Users/davec/hermes-webui/bootstrap.py`

_Importance: 7 · Confidence: 1_
