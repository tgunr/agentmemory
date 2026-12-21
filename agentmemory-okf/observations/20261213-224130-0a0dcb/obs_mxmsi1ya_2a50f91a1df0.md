---
type: CommandRun
title: Checked agentmemory storage and Hermes observer log
description: Terminal diagnostic inspected memory data sizes and observer log health
resource: agentmemory://observation/obs_mxmsi1ya_2a50f91a1df0
tags: ["agentmemory storage inspection", "Hermes observer logging", "LaunchAgents log rotation", "disk usage analysis", "commandrun"]
timestamp: 2026-12-14T04:45:54.658406+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 4
confidence: 1
---
# Summary

A terminal command checked agentmemory disk usage and the Hermes observer debug log. It found zero-byte database files, a 646M data directory, a 13M observer log with 92909 lines, and LaunchAgents related to memory and log rotation. This helps determine whether memory storage growth or observer logging needs attention.

## Facts
- Disk usage showed /Users/davec/data/agentmemory/agentmemory.db at 0B, /Users/davec/data/agentmemory/state_store.db at 0B, and /Users/davec/data/agentmemory/data at 646M.
- The observer log /Users/davec/.hermes/agentmemory_observer_debug.log was 13M, last modified Dec 13 22:45, and contained 92909 lines.
- The last log entries at 2026-12-14T04:45:27.387051+00:00 and 2026-12-14T04:45:27.446038+00:00 reported sending an observation for terminal in session 20261213_224130_0a0dcb and Observation success: 201.
- LaunchAgents listed included ai.hermes.basic-memory-obsidian-backfill.plist, com.davec.agentmemory-logrotate.plist, com.github.agentmemory.plist, com.github.agentmemory.plist.bak, and com.mcp.memory-server.plist.
- The terminal command exited with code 0 and no error message.

## Concepts
- agentmemory storage inspection
- Hermes observer logging
- LaunchAgents log rotation
- disk usage analysis

## Files
- `/Users/davec/data/agentmemory/agentmemory.db`
- `/Users/davec/data/agentmemory/state_store.db`
- `/Users/davec/data/agentmemory/data`
- `/Users/davec/.hermes/agentmemory_observer_debug.log`
- `/Users/davec/Library/LaunchAgents/com.davec.agentmemory-logrotate.plist`
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`
- `/Users/davec/Library/LaunchAgents/com.mcp.memory-server.plist`

_Importance: 4 · Confidence: 1_
