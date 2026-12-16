---
type: discovery
title: Inspect Hermes state database schema
description: Querying sessions table in ~/.hermes/state.db
resource: agentmemory://observation/obs_mto6rtpm_675e0d0be60c
tags: ["SQLite schema inspection", "Unix epoch timestamps", "Database discovery", "discovery"]
timestamp: 2026-09-05T09:34:21.992546+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 4
confidence: 1
---
# Summary

The agent ran a Python script to inspect the SQLite database schema and sample data for the sessions table. This was done to identify the correct timestamp columns and data formats for managing session history.

## Facts
- The sessions table contains columns: id, profile_name, started_at, ended_at, last_read_at, archived, and hidden.
- Timestamp columns identified: started_at, ended_at, last_activity_at, last_read_at.
- Timestamps are stored as floats (Unix epoch format).
- Database location: ~/.hermes/state.db

## Concepts
- SQLite schema inspection
- Unix epoch timestamps
- Database discovery

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
