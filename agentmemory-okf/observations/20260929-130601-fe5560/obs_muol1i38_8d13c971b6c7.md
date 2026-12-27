---
type: discovery
title: Hermes gateway service configuration discovered via launchctl
description: Investigating port of live gateway for desktop WS connection
resource: agentmemory://observation/obs_muol1i38_8d13c971b6c7
tags: ["launchd service discovery", "hermes-gateway", "WebSocket port investigation", "macOS launchctl", "discovery"]
timestamp: 2026-09-30T20:53:30.448601+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Ran launchctl print and lsof to locate the running Hermes gateway's port for desktop WebSocket communication. Discovered the gateway is managed by launchd service ai.hermes.gateway, executes the hermes binary with gateway run --external-supervisor, and logs to ~/.hermes/logs/. The actual listening port was not revealed in this output, so further investigation is needed.

## Facts
- Gateway service: ai.hermes.gateway running under gui/501 launchd domain
- Binary: /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes
- Command: hermes gateway run --external-supervisor (wrapped in osascript)
- Stderr timestamp module: hermes_cli.stderr_timestamp
- Log files: /Users/davec/.hermes/logs/gateway.log and gateway.error.log
- Port number was NOT found in this output; lsof on PID 75660 returned no visible listening socket info
- Hermes agent checkout at /Users/davec/.hermes/hermes-agent

## Concepts
- launchd service discovery
- hermes-gateway
- WebSocket port investigation
- macOS launchctl

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/Users/davec/.hermes/logs/gateway.log`
- `/Users/davec/.hermes/logs/gateway.error.log`

_Importance: 5 · Confidence: 1_
