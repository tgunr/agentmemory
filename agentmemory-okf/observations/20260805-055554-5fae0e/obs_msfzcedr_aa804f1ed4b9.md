---
type: discovery
title: Inspect Hermes WebUI service configuration and bootstrap
description: Analyzing launchd plists, server startup logic, and environment bootstrapping
resource: agentmemory://observation/obs_msfzcedr_aa804f1ed4b9
tags: ["launchd plists", "network isolation", "environment bootstrapping", "SIGPIPE handling", "Python venv", "discovery"]
timestamp: 2026-08-05T11:04:33.227454+00:00
source: agentmemory
session_id: 20260805_055554_5fae0e
importance: 5
confidence: 1
---
# Summary

The agent inspected the system's launchd configuration to identify running Hermes services and examined the entry point files. This reveals how the WebUI is managed as a background service and how its networking and environment are initialized.

## Facts
- LaunchAgents found: ai.hermes.gateway.plist, ai.hermes.webui-watchdog.plist, and ai.hermes.webui.plist
- ai.hermes.gateway is currently running with PID 84860
- server.py implements a SIGPIPE handler and has a 'HERMES_WEBUI_TEST_NETWORK_BLOCK' mode for network isolation
- bootstrap.py uses HERMES_WEBUI_PORT environment variable, defaulting to 8787
- bootstrap.py handles stripping 'export ' prefixes from environment variable snippets

## Concepts
- launchd plists
- network isolation
- environment bootstrapping
- SIGPIPE handling
- Python venv

## Files
- `server.py`
- `bootstrap.py`
- `~/Library/LaunchAgents/ai.hermes.webui.plist`

_Importance: 5 · Confidence: 1_
