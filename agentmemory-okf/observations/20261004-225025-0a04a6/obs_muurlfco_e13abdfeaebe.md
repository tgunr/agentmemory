---
type: Search
title: Python environment validation functions in bootstrap.py
description: Search results for launcher discovery and dual-environment compatibility checks
resource: agentmemory://observation/obs_muurlfco_e13abdfeaebe
tags: ["Python environment validation", "Hermes Agent venv integration", "HERMES_WEBUI_PYTHON", "bootstrap.py", "search"]
timestamp: 2026-10-05T04:43:34.772883+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A file search located key environment validation logic in bootstrap.py, including the discover_launcher_python and _python_can_run_webui_and_agent functions. These control Python interpreter selection and validate that a single environment can satisfy both WebUI and Hermes Agent dependencies, raising errors that direct users to HERMES_WEBUI_PYTHON when compatibility fails.

## Facts
- File searched: /Users/davec/hermes-webui/bootstrap.py
- Function discover_launcher_python defined at line 236, reads HERMES_WEBUI_PYTHON env var
- Function _python_can_run_webui_and_agent defined at line 252, tests importing yaml and run_agent.AIAgent
- RuntimeError raised at lines 302-305 when HERMES_WEBUI_DISABLE_LOCAL_VENV is set and environment cannot import both WebUI dependencies and Hermes Agent
- RuntimeError raised at lines 344-347 instructing to set HERMES_WEBUI_PYTHON to Hermes Agent venv Python or install WebUI requirements

## Concepts
- Python environment validation
- Hermes Agent venv integration
- HERMES_WEBUI_PYTHON
- bootstrap.py

## Files
- `/Users/davec/hermes-webui/bootstrap.py`

_Importance: 5 · Confidence: 1_
