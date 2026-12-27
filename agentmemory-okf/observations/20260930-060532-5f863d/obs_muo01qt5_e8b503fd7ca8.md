---
type: discovery
title: Listed Hermes agent home directory and logs
description: Explored /Users/davec/.hermes layout and /Users/davec/.hermes/logs to understand environment state
resource: agentmemory://observation/obs_muo01qt5_e8b503fd7ca8
tags: ["Hermes agent filesystem layout", "log rotation", "SQLite state databases", "agent configuration", "discovery"]
timestamp: 2026-09-30T11:05:49.813885+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 2
confidence: 1
---
# Summary

A terminal command listed the Hermes agent home directory and its logs folder to survey the environment. The output revealed a large multi-component agent installation with config files, several SQLite state databases, and extensive rotated logs. This routine reconnaissance establishes the filesystem layout and log locations for future debugging or maintenance.

## Facts
- Agent home directory is /Users/davec/.hermes and contains config.yaml, SOUL.md, skills/, plugins/, webui/, and multiple SQLite databases (state.db, sessions.db, kanban.db, shared-state.db, verification_evidence.db).
- The logs/ directory contains agent.log (about 2.57 MB, modified Sep 30 06:05) plus rotated logs agent.log.1/.2/.3 (about 5 MB each) and dated bootstrap-*.log files.
- The dispatcher log listing output was truncated after the bootstrap logs, so the full log inventory was not captured.
- Other notable entries include gateway/ (with gateway.pid, gateway.sock, gateway_state.json), backups/, checkpoints/, cron/, plans/, sessions/, and pending_messages/.

## Concepts
- Hermes agent filesystem layout
- log rotation
- SQLite state databases
- agent configuration

## Files
- `/Users/davec/.hermes`
- `/Users/davec/.hermes/logs`
- `/Users/davec/.hermes/logs/agent.log`
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
