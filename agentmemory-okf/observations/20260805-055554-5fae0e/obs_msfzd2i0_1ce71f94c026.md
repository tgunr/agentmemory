---
type: CommandRun
title: Inspected webui venv and watchdog script; flask missing
description: Post-tool-call terminal check of /Users/davec/.venv and webui-watchdog.sh
resource: agentmemory://observation/obs_msfzd2i0_1ce71f94c026
tags: ["Python virtual environment dependency check", "launchd LaunchAgent service management macOS", "watchdog health check and auto-restart", "flask missing dependency", "commandrun"]
timestamp: 2026-08-05T11:05:04.484692+00:00
source: agentmemory
session_id: 20260805_055554_5fae0e
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic command to verify the venv the webui PLIST uses and inspect its watchdog script. Python 3.13.2 is present but flask and yaml are missing, and no webui-relevant packages are installed, meaning the webui cannot currently run in this venv. The watchdog script checks port 8787 health every 5 minutes and restarts the ai.hermes.webui launchd service via launchctl if unhealthy.

## Facts
- Target venv: /Users/davec/.venv, python3 -> python, Python 3.13.2
- import flask fails with ModuleNotFoundError; yaml also not importable
- pip list shows no webui-relevant packages (flask, yaml, httpx, uvicorn, gunicorn, waitress, werkzeug)
- Watchdog script at /Users/davec/.hermes/scripts/webui-watchdog.sh monitors port 8787
- Watchdog health URL: http://127.0.0.1:8787/health; log at $HOME/.hermes/logs/webui-watchdog.log
- Watchdog restarts via launchctl bootout/bootstrap using ${HOME}/Library/LaunchAgents/ai.hermes.webui.plist

## Concepts
- Python virtual environment dependency check
- launchd LaunchAgent service management macOS
- watchdog health check and auto-restart
- flask missing dependency

## Files
- `/Users/davec/.venv/bin/python3`
- `/Users/davec/.hermes/scripts/webui-watchdog.sh`
- `/Users/davec/Library/LaunchAgents/ai.hermes.webui.plist`

_Importance: 5 · Confidence: 1_
