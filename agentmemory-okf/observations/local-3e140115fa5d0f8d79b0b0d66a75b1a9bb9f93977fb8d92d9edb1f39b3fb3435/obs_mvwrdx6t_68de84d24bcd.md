---
type: discovery
title: Inspect Hermes session database schema and content
description: Querying state.db to understand session history and metadata
resource: agentmemory://observation/obs_mvwrdx6t_68de84d24bcd
tags: ["SQLite schema inspection", "session management", "metadata analysis", "discovery"]
timestamp: 2026-10-31T18:52:59.329963+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 5
confidence: 1
---
# Summary

Executed a Python script to inspect the SQLite database managing Hermes sessions. This revealed the database schema and provided a summary of recent activity, session counts by source, and a breakdown of sessions started on the current day.

## Facts
- Database file located at /Users/davec/.hermes/state.db
- The 'sessions' table contains extensive metadata including 'source', 'created_source', 'started_at', 'archived', 'cwd', and 'title'
- Session sources include: cron (1083), desktop (326), tui (283), claude (282), oneshot (50), etc.
- The 'archived' column exists in the schema

## Concepts
- SQLite schema inspection
- session management
- metadata analysis

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
