---
type: FileRead
title: Read bootstrap.py agent discovery and Python env validation (lines 220-303)
description: /Users/davec/hermes-webui/bootstrap.py
resource: agentmemory://observation/obs_muupqba2_0e28b780c8db
tags: ["Python environment validation", "Hermes agent discovery", "PYTHONPATH management", "fileread"]
timestamp: 2026-10-05T03:51:23.542978+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

Read a section of bootstrap.py covering Hermes agent directory discovery, launcher Python selection, and Python environment validation. The code ensures the chosen interpreter can import both PyYAML and run_agent.AIAgent, preferring the agent's venv when the WebUI's local venv lacks the agent package.

## Facts
- discover_hermes_agent_dir checks candidate paths including /usr/local/lib/hermes-agent, validating run_agent.py existence, with fallbacks to _agent_dir_from_hermes_cli and _agent_dir_from_python
- discover_launcher_python prioritizes HERMES_WEBUI_PYTHON env var, then agent_dir venv paths (venv/bin/python, .venv/bin/python, Windows variants), then REPO_ROOT .venv, then system python3/python
- _python_can_run_webui_and_agent validates interpreter by importing yaml and run_agent.AIAgent, prepending agent_dir to PYTHONPATH with os.pathsep handling to avoid leading-separator footgun
- ensure_python_has_webui_deps returns a Python that can run both WebUI and agent, preferring agent venv candidates when local .venv lacks agent, and raises RuntimeError if HERMES_WEBUI_DISABLE_LOCAL_VENV is set and no usable interpreter found

## Concepts
- Python environment validation
- Hermes agent discovery
- PYTHONPATH management

## Files
- `/Users/davec/hermes-webui/bootstrap.py`

_Importance: 4 · Confidence: 1_
