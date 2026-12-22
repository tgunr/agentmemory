---
type: CommandRun
title: SQLite query fails due to missing created_at column
description: Terminal command in /home/davec/.hermes querying state.db
resource: agentmemory://observation/obs_mxw1knwd_350fd61c65ce
tags: ["SQLite", "database schema", "SQL query", "state.db", "commandrun"]
timestamp: 2026-12-20T16:09:48.541401+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to query the sessions table in state.db using SQLite, selecting id, title, and created_at columns. The query failed because the created_at column does not exist in the sessions table, indicating a schema mismatch between the application's expectations and the actual database structure.

## Facts
- Command queried sessions table selecting id, title, created_at columns
- SQLite error: no such column: created_at
- Database file: /home/davec/.hermes/state.db
- Task ID: c256015a-b8c2-4860-ba2b-562a750c9f83
- Exit code was 0 despite SQL prepare error

## Concepts
- SQLite
- database schema
- SQL query
- state.db

## Files
- `/home/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
