---
type: CommandRun
title: Search Hermes logs for session and 404 errors
description: Scanning system logs for connectivity and session-related issues
resource: agentmemory://observation/obs_mto6rgop_b81385e91ba6
tags: ["log analysis", "WebSocket disconnects", "database access error", "HTTP 404 error", "commandrun"]
timestamp: 2026-09-05T09:34:05.108459+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 5
confidence: 1
---
# Summary

The user executed a Python script to parse Hermes log files for 'Session not found' or '404' errors. The scan revealed database access issues, provider-related 404 errors, and frequent WebSocket disconnections.

## Facts
- Found 'unable to open database file' error when reading profile session 'ranch' in hermes_cli.web_server.
- Detected an 'HTTP 404: No allowed provider' error during auxiliary title generation.
- Observed multiple WebSocket (WS) client disconnects (code 1005) in tui_gateway.ws.
- Logs confirm successful conversation turns and session snapshots for session 20260905_041404_21d523.

## Concepts
- log analysis
- WebSocket disconnects
- database access error
- HTTP 404 error

## Files
- `~/.hermes/logs/gateway.log`
- `~/.hermes/logs/gateway.error.log`
- `~/.hermes/logs/tui_gateway_crash.log`
- `~/.hermes/logs/agent.log`
- `~/.hermes/logs/errors.log`
- `~/.hermes/logs/webui.log`

_Importance: 5 · Confidence: 1_
