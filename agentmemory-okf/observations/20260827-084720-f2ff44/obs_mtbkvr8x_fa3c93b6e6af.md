---
type: FileRead
title: Read Hermes Gateway LaunchAgent plist configuration
description: /Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist
resource: agentmemory://observation/obs_mtbkvr8x_fa3c93b6e6af
tags: ["macOS LaunchAgent plist", "hermes gateway daemon", "launchd ThrottleInterval ExitTimeOut", "fileread"]
timestamp: 2026-08-27T13:48:19.757632+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

Read the macOS LaunchAgent plist that manages the Hermes Gateway daemon. The plist configures auto-start with crash recovery, sets Python virtualenv paths, defines logging, and includes tuned throttle/exit timeout values to prevent respawn storms while allowing graceful shutdown.

## Facts
- LaunchAgent Label: ai.hermes.gateway
- Program: /Users/davec/.hermes/hermes-agent/.venv/bin/python -m hermes_cli.main gateway run --replace --external-supervisor
- WorkingDirectory: /Users/davec/.hermes
- RunAtLoad: true, KeepAlive: true
- ThrottleInterval: 30 seconds (prevents crash-loop respawn storms)
- ExitTimeOut: 25 seconds (graceful drain before SIGKILL)
- LimitLoadToSessionType: Aqua, Background
- SoftResourceLimits NumberOfFiles: 4096
- Logs: stdout=/Users/davec/.hermes/logs/gateway.log, stderr=/Users/davec/.hermes/logs/gateway.error.log
- Environment variables set: PATH, VIRTUAL_ENV, HERMES_HOME

## Concepts
- macOS LaunchAgent plist
- hermes gateway daemon
- launchd ThrottleInterval ExitTimeOut

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 5 · Confidence: 1_
