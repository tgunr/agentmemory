---
type: FileRead
title: Read bootstrap.py agent discovery logic (lines 160-239)
description: /Users/davec/hermes-webui/bootstrap.py
resource: agentmemory://observation/obs_muuqagi0_0605fe9fc683
tags: ["agent directory discovery", "Python venv detection", "bootstrap configuration", "fileread"]
timestamp: 2026-10-05T04:07:03.426782+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

Read the agent directory discovery and Python launcher detection logic in bootstrap.py. The code discovers the hermes-agent directory via environment variables, default filesystem paths, HERMES CLI introspection, and Python module spec lookup for run_agent. This is core bootstrap configuration for locating the agent venv.

## Facts
- File: /Users/davec/hermes-webui/bootstrap.py, 707 total lines, 28863 bytes
- Read lines 160-239 (offset 160, limit 80), output truncated
- _agent_dir_from_python() runs `importlib.util.find_spec("run_agent")` via subprocess to locate run_agent.py and return its parent directory
- discover_agent_dir() checks candidates: HERMES_WEBUI_AGENT_DIR env, ~/.hermes/hermes-agent, REPO_ROOT.parent/hermes-agent, ~/.hermes/hermes-agent, ~/hermes-agent, /usr/local/lib/hermes-agent
- discover_agent_dir() falls back to _agent_dir_from_hermes_cli() then _agent_dir_from_python(discover_launcher_python(None))
- discover_launcher_python() first checks HERMES_WEBUI_PYTHON env var
- Shebang parsing skips `/usr/bin/env` indirection and extracts absolute interpreter paths not named "env"

## Concepts
- agent directory discovery
- Python venv detection
- bootstrap configuration

## Files
- `/Users/davec/hermes-webui/bootstrap.py`

_Importance: 5 · Confidence: 1_
