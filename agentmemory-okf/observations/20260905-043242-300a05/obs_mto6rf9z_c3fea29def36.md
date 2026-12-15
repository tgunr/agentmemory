---
type: CommandRun
title: Query Hermes session state database
description: Inspecting session metadata via SQLite
resource: agentmemory://observation/obs_mto6rf9z_c3fea29def36
tags: ["SQLite database", "session management", "state persistence", "commandrun"]
timestamp: 2026-09-05T09:34:03.285183+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 4
confidence: 1
---
# Summary

A Python script was executed to query the Hermes state database for specific session IDs. The results provide status details for a past archived session and the current active session.

## Facts
- Database location: ~/.hermes/state.db
- Session '20260805_055554_5fae0e' is archived (archived=1) and completed.
- Session '20260905_043242_300a05' is currently active (ended_at=None) and not archived.
- Both sessions use the 'default' profile from 'desktop' source.

## Concepts
- SQLite database
- session management
- state persistence

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
