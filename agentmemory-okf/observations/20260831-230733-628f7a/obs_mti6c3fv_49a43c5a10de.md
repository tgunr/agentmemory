---
type: Search
title: Session-related code found in hermes_state.py
description: Searched for session class/method definitions and CREATE TABLE statements
resource: agentmemory://observation/obs_mti6c3fv_49a43c5a10de
tags: ["session management", "database schema", "SQLite CREATE TABLE", "Python class hierarchy", "search"]
timestamp: 2026-09-01T04:35:31.049328+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 5
confidence: 1
---
# Summary

A search was run on hermes_state.py to locate session management code including class definitions, __init__ methods, create/save methods, and CREATE TABLE statements. The results reveal SessionDB as the primary session database class with async wrapper AsyncSessionDB, along with several session-specific error classes and SQLite schema definitions for telegram topic bindings.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/hermes_state.py
- SessionDB class defined at line 4385, extending SessionSearchMixin, SessionSchemaMixin, SessionPortabilityMixin
- SessionDB.__init__ at line 4514 with db_path and read_only parameters
- create_session method at line 6110 taking session_id, source, and **kwargs
- AsyncSessionDB class at line 15217 wrapping a SessionDB instance
- CREATE TABLE statements at lines 14390, 14403, 14442 for telegram_dm_topic_mode and telegram_dm_topic_bindings tables
- Multiple session-related error classes defined (lines 148-4383): SessionResumeTooLargeError, SessionExportTooLargeError, CompressionSessionClosedError, CompressionSessionBusyError, SessionCompressionInProgressError, SessionTurnLeaseLostError
- Total 17 matches across the file

## Concepts
- session management
- database schema
- SQLite CREATE TABLE
- Python class hierarchy

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state.py`

_Importance: 5 · Confidence: 1_
