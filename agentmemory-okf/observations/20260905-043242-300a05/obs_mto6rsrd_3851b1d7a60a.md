---
type: CommandRun
title: Query session metadata from Hermes state database
description: Inspecting session history via SQLite
resource: agentmemory://observation/obs_mto6rsrd_3851b1d7a60a
tags: ["sqlite3", "session management", "metadata retrieval", "commandrun"]
timestamp: 2026-09-05T09:34:20.759138+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 3
confidence: 1
---
# Summary

The agent executed a Python script to query the internal Hermes SQLite database for specific session details. This was done to retrieve titles and metadata for two specific session IDs to understand their context or error states.

## Facts
- Database location: ~/.hermes/state.db
- Session 20260905_043242_300a05 title: "Error occurred in handler for 'hermes:api'…"
- Session 20260905_041404_21d523 title: "A cron task shows:"
- Both sessions have profile_name 'default' and source 'desktop'

## Concepts
- sqlite3
- session management
- metadata retrieval

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
