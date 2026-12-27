---
type: CommandRun
title: Inspect launchctl SSH tunnel service
description: com.davec.agentmemory-tunnel service status
resource: agentmemory://observation/obs_my1deobw_7c0df3a1ed4a
tags: ["launchctl", "SSH tunnel", "macOS service management", "commandrun"]
timestamp: 2026-12-24T09:39:55.436679+00:00
source: agentmemory
session_id: local-a83385db4c0b240be9bf7038e88955c348bb8e294d96632f29ccfa7477665f5b
importance: 3
confidence: 1
---
# Summary

Queried launchctl for the agentmemory-tunnel service to inspect its configuration. The service runs /usr/bin/ssh with keepalive and runatload properties, and uses the system SSH auth socket. No remote/port/target details appeared in the filtered output.

## Facts
- Service name: com.davec.agentmemory-tunnel
- Program: /usr/bin/ssh
- SSH_AUTH_SOCK: /var/run/com.apple.launchd.v7eQOOfH17/Listeners
- Properties: keepalive | runatload | inferred program
- Exit code 0, no errors

## Concepts
- launchctl
- SSH tunnel
- macOS service management

_Importance: 3 · Confidence: 1_
