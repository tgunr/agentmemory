---
type: discovery
title: System Environment and LaunchAgent Inspection
description: Investigating background processes and Hermes gateway configuration
resource: agentmemory://observation/obs_mxokthq8_68095fd04d64
tags: ["LaunchAgents", "macOS launchd", "process supervision", "environment variables", "hermes gateway", "discovery"]
timestamp: 2026-12-15T10:46:23.744585+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 5
confidence: 1
---
# Summary

The agent performed a system reconnaissance to identify running background services and the configuration of the Hermes gateway. It inspected the `ai.hermes.gateway.plist` to understand how the gateway service is launched, supervised, and where its logs are stored.

## Facts
- Hostname is Mini.local, user is davec (UID 501).
- `ai.hermes.gateway` is running as a LaunchAgent (PID 3748).
- The gateway is managed via an osascript wrapper executing `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes gateway run`.
- Logs are directed to `/Users/davec/.hermes/logs/gateway.log` and `/Users/davec/.hermes/logs/gateway.error.log`.
- `HERMES_HOME` is set to `/Users/davec/.hermes`.
- The environment contains numerous specialized tool paths (node, pnpm, python, ffmpeg, just) within `.hermes`.

## Concepts
- LaunchAgents
- macOS launchd
- process supervision
- environment variables
- hermes gateway

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`
- `~/.hermes/logs/gateway.log`
- `~/.hermes/logs/gateway.error.log`

_Importance: 5 · Confidence: 1_
