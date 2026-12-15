---
type: discovery
title: Inspect Hermes WebUI LaunchAgent and Python environments
description: Checking environment variables, repo venv version, and 3.14 candidates
resource: agentmemory://observation/obs_mvjme3va_220aff4254fe
tags: ["LaunchAgent", "Python venv", "uv python management", "environment variables", "discovery"]
timestamp: 2026-10-22T14:12:09.581638+00:00
source: agentmemory
session_id: 20261022_090155_b317ff
importance: 4
confidence: 1
---
# Summary

The user inspected the system configuration for the Hermes WebUI agent. This revealed the current Python version (3.11.11) used by the repository and identified potential Python 3.14 environments available for testing or migration.

## Facts
- LaunchAgent `ai.hermes.webui.plist` is enabled and runs `bootstrap.py` via `/Users/davec/.venv/bin/python3`
- HERMES_WEBUI_PYTHON is set to `/Users/davec/.venv/bin/python3`
- Repository venv is Python 3.11.11 (uv managed)
- Two Python 3.14 candidate environments found in `~/.hermes/installs/`
- Logs are located at `~/.hermes/logs/webui.log` and `webui.error.log`

## Concepts
- LaunchAgent
- Python venv
- uv python management
- environment variables

## Files
- `~/Library/LaunchAgents/ai.hermes.webui.plist`
- `/Users/davec/hermes-webui/bootstrap.py`
- `~/.hermes/logs/webui.log`
- `~/.hermes/logs/webui.error.log`

_Importance: 4 · Confidence: 1_
