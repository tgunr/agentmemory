---
type: discovery
title: Agentmemory log architecture and rotation mechanism
description: System configuration for log management and disk usage control
resource: agentmemory://observation/obs_mxmt0e8p_7f5b46cf0860
tags: ["log rotation", "launchd", "copy-truncate", "iii engine", "disk usage management", "discovery"]
timestamp: 2026-12-14T05:00:10.393620+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 7
confidence: 1
---
# Summary

Discovered the full logging and disk management architecture for agentmemory on macOS. This includes launchd configurations, the specific rotation script used to prevent disk exhaustion from the iii engine, and critical file paths for both logs and the state database.

## Facts
- Live logs are located at /tmp/agentmemory.stdout.log and /tmp/agentmemory.stderr.log, managed by launchd.
- The 'iii engine' generates high log volume (tens of MB/hour) due to 'Checking trigger scope' messages.
- Rotation script ~/.agentmemory/rotate-agentmemory-logs.sh runs via LaunchAgent com.davec.agentmemory-logrotate every 900 seconds.
- Rotation strategy: copy-truncates at 50MB, gzips archives into ~/.agentmemory/logs/, and retains the newest 7 archives per stream.
- The primary database is a directory at ~/data/agentmemory/data/state_store.db.
- Potential pitfall: 'Terminated: 15' in rotate.log indicates race conditions during large file rotation, suggesting a need for flock guards.

## Concepts
- log rotation
- launchd
- copy-truncate
- iii engine
- disk usage management

## Files
- `/Users/davec/.agentmemory/rotate-agentmemory-logs.sh`
- `/Users/davec/Library/LaunchAgents/com.davec.agentmemory-logrotate.plist`
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`
- `/tmp/agentmemory.stdout.log`
- `/tmp/agentmemory.stderr.log`
- `/Users/davec/data/agentmemory/data/state_store.db`

_Importance: 7 · Confidence: 1_
