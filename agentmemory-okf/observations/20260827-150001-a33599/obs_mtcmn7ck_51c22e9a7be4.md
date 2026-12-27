---
type: FileRead
title: Read session-transfer skill documentation
description: Skill describing how to move individual Hermes sessions between profiles via SessionDB/SQLite
resource: agentmemory://observation/obs_mtcmn7ck_51c22e9a7be4
tags: ["Hermes Agent profiles", "SessionDB API", "SQLite session migration", "FTS5 index rebuild", "execute_code", "session_search", "fileread"]
timestamp: 2026-08-28T07:25:26.131065+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

The agent read a Hermes skill document describing session migration between profiles. The document provides SQLite-based transfer steps and database layout details relevant to moving conversations between Hermes profiles. The content was truncated mid-script, so only the first part of the transfer logic is visible.

## Facts
- Skill name is session-transfer, version 1.0.0, author Hermes Agent, MIT license, covering transfer of individual sessions between Hermes profiles using the SessionDB API and SQLite.
- It works around the missing `hermes sessions import` CLI command referenced by GitHub issue #8650.
- Global/default database is ~/.hermes/state.db; named profiles use ~/.hermes/profiles/<name>/state.db.
- Sessions with ended_at IS NULL are considered active, and session_search uses FTS5 indexes that must be rebuilt after manual inserts.
- Workflow: locate session with session_search or a SQLite query against the sessions table, then run a transfer script via execute_code that reads the sessions and messages rows and inserts them into the target database.
- Example uses SESSION_ID 20260706_175108_cf5f08 and target ~/.hermes/profiles/cc/state.db; the observed output was truncated after the target-existence check.

## Concepts
- Hermes Agent profiles
- SessionDB API
- SQLite session migration
- FTS5 index rebuild
- execute_code
- session_search

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/SKILL.md`

_Importance: 4 · Confidence: 1_
