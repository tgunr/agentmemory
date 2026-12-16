---
type: CommandRun
title: Inspect agentmemory launch agents and debug logs
description: Checking status of agentmemory-logrotate and hermes observer logs
resource: agentmemory://observation/obs_mxmsepr1_160aa00dd68f
tags: ["launchd", "launchctl", "log rotation", "background agents", "commandrun"]
timestamp: 2026-12-14T04:43:18.877239+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 3
confidence: 1
---
# Summary

The user ran diagnostic commands to check the status of agentmemory background processes. The output confirms the existence of the logrotate launch agent and reveals a 13MB debug log file for the hermes observer.

## Facts
- launchctl shows com.davec.agentmemory-logrotate and com.github.agentmemory are registered
- The logrotate plist is located at ~/Library/LaunchAgents/com.davec.agentmemory-logrotate.plist
- The hermes observer debug log at ~/.hermes/agentmemory_observer_debug.log is 13MB in size

## Concepts
- launchd
- launchctl
- log rotation
- background agents

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.agentmemory-logrotate.plist`
- `/Users/davec/.hermes/agentmemory_observer_debug.log`

_Importance: 3 · Confidence: 1_
