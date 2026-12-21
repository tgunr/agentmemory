---
type: CommandRun
title: Inspected ~/.hermes/profiles/ai/state.db FTS schema and triggers
description: Diagnostic Python/sqlite3 check of the ai profile session database
resource: agentmemory://observation/obs_mtai6voi_8fb4e501b6fd
tags: ["SQLite FTS5", "external content FTS table", "trigram tokenizer", "FTS sync triggers", "sqlite3 Python", "session/profile schema", "commandrun"]
timestamp: 2026-08-26T19:45:13.695498+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 4
confidence: 1
---
# Summary

A diagnostic script inspected the ai profile's SQLite session database to understand its full-text-search schema before making changes. The output confirmed dual FTS5 indexes (default and trigram) kept in sync by explicit triggers, and revealed that some sessions carry a NULL profile_name. This matters because any migration or rebuild of message text must update both indexes and preserve the existing trigger behavior.

## Facts
- Target DB is ~/.hermes/profiles/ai/state.db (SQLite), queried with Python sqlite3.
- sessions.profile_name has only two distinct values: NULL and 'ai'.
- Most recent sessions: 20260826_144317_c5c4b2 (profile NULL, "Move session 20260826_095759_48b148 into profile, project TurboQuant"), 20260826_042520_24540e ('ai', "Set up /project-workspace-setup"), 20260826_035235_b6afaf ('ai', "Turboquant model work").
- FTS tables present: messages_fts plus shadow tables messages_fts_data/_idx/_content/_docsize/_config, and a trigram set messages_fts_trigram plus _data/_idx/_content/_docsize/_config.
- messages_fts is defined as CREATE VIRTUAL TABLE messages_fts USING fts5(content) (single content column/arg).
- messages_fts_trigram is defined as CREATE VIRTUAL TABLE messages_fts_trigram USING fts5(content, tokenize='trigram').
- Six triggers maintain FTS index sync: messages_fts_insert, messages_fts_delete, messages_fts_update, messages_fts_trigram_insert, messages_fts_trigram_delete, messages_fts_trigram_update.

## Concepts
- SQLite FTS5
- external content FTS table
- trigram tokenizer
- FTS sync triggers
- sqlite3 Python
- session/profile schema

## Files
- `~/.hermes/profiles/ai/state.db`

_Importance: 4 · Confidence: 1_
