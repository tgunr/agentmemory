---
type: CommandRun
title: Hermes gateway status and API server port configuration
description: Terminal checked launchd service status and port settings
resource: agentmemory://observation/obs_mxvumlmd_698d54def9bf
tags: ["launchd service supervision", "API server port configuration", "Hermes gateway", "commandrun"]
timestamp: 2026-12-20T12:55:21.588399+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 5
confidence: 1
---
# Summary

The command verified the Hermes gateway runs under launchd supervision on macOS and confirmed the API server defaults to port 8642, overridable via the API_SERVER_PORT environment variable. This establishes how the gateway service is managed and how clients connect to it.

## Facts
- Launchd plist located at /Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist
- Gateway supervised by launchd with PID 21476
- Auto-start at login and auto-restart on crash are available
- DEFAULT_PORT = 8642 in gateway/platforms/api_server.py line 172
- Port overridden via API_SERVER_PORT environment variable (api_server.py line 185)
- Secondary multiplex profiles live at /p/<profile>/...

## Concepts
- launchd service supervision
- API server port configuration
- Hermes gateway

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`
- `gateway/platforms/api_server.py`
- `hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
