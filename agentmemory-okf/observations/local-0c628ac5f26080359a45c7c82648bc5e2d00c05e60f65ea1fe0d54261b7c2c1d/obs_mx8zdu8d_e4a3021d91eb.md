---
type: CommandRun
title: Inspected launchd agent keepalive settings on macOS
description: Checked hostname, user, and ai.hermes.gateway.plist for KeepAlive/ThrottleInterval behavior
resource: agentmemory://observation/obs_mx8zdu8d_e4a3021d91eb
tags: ["launchd KeepAlive", "LaunchAgents plist", "ThrottleInterval respawn interval", "macOS service management", "commandrun"]
timestamp: 2026-12-04T12:49:48.877300+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

The agent ran a diagnostic command on macOS to determine the machine identity and inspect its Hermes gateway launchd configuration for restart behavior. The findings show KeepAlive is enabled with a custom ThrottleInterval, which is relevant to understanding why or how the gateway respawns after a crash or token renewal.

## Facts
- Hostname is Mini.local and the logged-in user is davec on macOS.
- The LaunchAgents plist ai.hermes.gateway.plist contains a Label key and a KeepAlive key set to true, which causes the agent to respawn after exit.
- KeepAlive=true honors RestartPreventExitStatus, so exits with a restart-prevented status will not respawn.
- ThrottleInterval raises launchd's default 10s minimum respawn interval, controlling how quickly the gateway restarts.

## Concepts
- launchd KeepAlive
- LaunchAgents plist
- ThrottleInterval respawn interval
- macOS service management

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 5 · Confidence: 1_
