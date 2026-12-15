---
type: CommandRun
title: Inspect Hermes Web UI startup logs
description: Checking the latest log entries from webui.log
resource: agentmemory://observation/obs_mu1gn7vj_711eb0c215b0
tags: ["web server startup", "Hermes Web UI", "configuration management", "commandrun"]
timestamp: 2026-09-14T16:31:43.498908+00:00
source: agentmemory
session_id: 20260914_112945_75f89a
importance: 2
confidence: 1
---
# Summary

The user ran a tail command on the Hermes Web UI log to verify the current runtime configuration. The logs confirm the application is successfully listening on port 8787 and has initialized core background threads.

## Facts
- Hermes Web UI is running on http://0.0.0.0:8787
- Repo root is /Users/davec/hermes-webui
- Config file located at /Users/davec/.hermes/config.yaml
- Python interpreter used: /Users/davec/.venv/bin/python3
- State directory: /Users/davec/.hermes/webui

## Concepts
- web server startup
- Hermes Web UI
- configuration management

## Files
- `~/.hermes/logs/webui.log`
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
