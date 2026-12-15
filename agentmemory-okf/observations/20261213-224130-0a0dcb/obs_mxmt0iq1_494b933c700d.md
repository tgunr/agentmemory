---
type: discovery
title: agentmemory log rotation and disk usage details
description: Retrieval of system maintenance and logging architecture
resource: agentmemory://observation/obs_mxmt0iq1_494b933c700d
tags: ["log rotation", "launchd", "copy-truncate", "disk usage", "iii engine", "discovery"]
timestamp: 2026-12-14T05:00:16.201085+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 7
confidence: 1
---
# Summary

The user queried how agentmemory manages logs to prevent disk fill. The retrieved memory provides a complete map of log paths, the rotation mechanism using launchd and a shell script, and identifies the iii engine as a source of log spam.

## Facts
- Live logs: /tmp/agentmemory.stdout.log and /tmp/agentmemory.stderr.log (managed by launchd via ~/Library/LaunchAgents/com.github.agentmemory.plist)
- The iii engine produces high volume 'Checking trigger scope' logs at info level (tens of MB/hour)
- Rotation script: ~/.agentmemory/rotate-agentmemory-logs.sh
- Rotation managed by LaunchAgent com.davec.agentmemory-logrotate (runs every 900s)
- Rotation strategy: Copy-truncates at 50MB, gzips archives in ~/.agentmemory/logs/, retains 7 newest archives
- Database location: ~/data/agentmemory/data/state_store.db
- Other logs: ~/.hermes/agentmemory_observer_debug.log and ~/.hermes/logs/gateway.error.log
- Potential issue: 'Terminated: 15' in rotate.log indicates overlapping runs; suggests adding flock guard

## Concepts
- log rotation
- launchd
- copy-truncate
- disk usage
- iii engine

## Files
- `/Users/davec/.agentmemory/rotate-agentmemory-logs.sh`
- `/Users/davec/Library/LaunchAgents/com.davec.agentmemory-logrotate.plist`
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`
- `/tmp/agentmemory.stdout.log`
- `/tmp/agentmemory.stderr.log`
- `/Users/davec/data/agentmemory/data/state_store.db`

_Importance: 7 · Confidence: 1_
