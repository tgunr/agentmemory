---
type: CommandRun
title: List SQLite tables in Hermes state database
description: Python heredoc queried sqlite_master to enumerate all tables in state.db
resource: agentmemory://observation/obs_mxykobq3_8907acbd6d7d
tags: ["SQLite schema introspection", "Hermes state database", "commandrun"]
timestamp: 2026-12-22T10:40:04.443017+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal command connected to the Hermes SQLite state database and listed all table names via sqlite_master. The output reveals a complex schema covering session management, hosted room policies, FTS indexes, worker tracking, and delivery obligations. This documents the database structure used by the Hermes system for future reference.

## Facts
- Database path: /home/davec/.hermes/state.db
- Query executed: select name from sqlite_master where type='table'
- Command duration: 262 ms, exit code: 0, no error
- Tables include sessions, messages, hosted_room_*, gateway_routing, worker_executions, messages_fts tables
- Command flagged as script execution via heredoc and auto-approved by saved 'always' approval

## Concepts
- SQLite schema introspection
- Hermes state database

## Files
- `/home/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
