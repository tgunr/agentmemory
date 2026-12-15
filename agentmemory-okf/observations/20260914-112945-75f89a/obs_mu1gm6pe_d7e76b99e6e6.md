---
type: discovery
title: Inspect Hermes WebUI LaunchAgent configuration
description: Reading ~/Library/LaunchAgents/ai.hermes.webui.plist
resource: agentmemory://observation/obs_mu1gm6pe_d7e76b99e6e6
tags: ["macOS LaunchAgent", "plist configuration", "service environment variables", "discovery"]
timestamp: 2026-09-14T16:30:55.336120+00:00
source: agentmemory
session_id: 20260914_112945_75f89a
importance: 4
confidence: 1
---
# Summary

The agent inspected the macOS LaunchAgent plist for the Hermes WebUI service. This reveals the service's environment variables, execution path, port, and logging configuration.

## Facts
- Hermes WebUI runs via /Users/davec/hermes-webui/bootstrap.py
- Host is configured to 0.0.0.0 on port 8787
- Python environment uses /Users/davec/.venv/bin/python3
- Logs are located at /Users/davec/.hermes/logs/webui.log and webui.error.log
- HERMES_HOME is set to /Users/davec/.hermes

## Concepts
- macOS LaunchAgent
- plist configuration
- service environment variables

## Files
- `~/Library/LaunchAgents/ai.hermes.webui.plist`
- `/Users/davec/hermes-webui/bootstrap.py`
- `/Users/davec/.hermes/logs/webui.log`
- `/Users/davec/.hermes/logs/webui.error.log`

_Importance: 4 · Confidence: 1_
