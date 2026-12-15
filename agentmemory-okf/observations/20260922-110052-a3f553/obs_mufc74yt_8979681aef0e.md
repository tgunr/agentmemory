---
type: CommandRun
title: Check ai.hermes.webui service status
description: Inspecting launchd service configuration and running process
resource: agentmemory://observation/obs_mufc74yt_8979681aef0e
tags: ["launchd", "macOS service management", "background process", "python virtual environment", "commandrun"]
timestamp: 2026-09-24T09:36:01.250618+00:00
source: agentmemory
session_id: 20260922_110052_a3f553
importance: 3
confidence: 1
---
# Summary

The user executed launchctl to inspect the Hermes WebUI background service. The service is currently running under PID 3044 using a python bootstrap script in a virtual environment.

## Facts
- Service Label: ai.hermes.webui
- PID: 3044
- Program: /Users/davec/.venv/bin/python3
- Command: /Users/davec/.venv/bin/python3 /Users/davec/hermes-webui/bootstrap.py --no-browser
- Log path: /Users/davec/.hermes/logs/webui.log
- Error log path: /Users/davec/.hermes/logs/webui.error.log

## Concepts
- launchd
- macOS service management
- background process
- python virtual environment

## Files
- `/Users/davec/hermes-webui/bootstrap.py`
- `/Users/davec/.hermes/logs/webui.log`
- `/Users/davec/.hermes/logs/webui.error.log`

_Importance: 3 · Confidence: 1_
