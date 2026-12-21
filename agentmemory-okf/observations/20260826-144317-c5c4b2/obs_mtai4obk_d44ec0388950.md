---
type: discovery
title: Loaded session-transfer skill: moving sessions between Hermes profiles
description: Workaround for missing `hermes sessions import` command (GitHub issue #8650)
resource: agentmemory://observation/obs_mtai4obk_d44ec0388950
tags: ["Hermes profiles", "session transfer", "SQLite migration", "SessionDB API", "FTS5 index rebuild", "session_search tool", "execute_code", "hermes sessions import", "discovery"]
timestamp: 2026-08-26T19:43:30.846359+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

The agent loaded the session-transfer skill, which documents a SQLite-based procedure for copying or moving a single Hermes session between profiles because the `hermes sessions import` CLI command does not exist. The skill specifies the database paths for global and named profiles, notes that FTS5 search indexes must be rebuilt after manual inserts, and provides a full execute_code transfer script that copies the sessions and messages rows using PRAGMA-derived column names.

## Facts
- Skill name: session-transfer, version 1.0.0, author Hermes Agent, MIT license, platforms linux/macos/windows
- Transfers individual sessions between Hermes profiles using the SessionDB API and SQLite
- Works around the missing `hermes sessions import` CLI command (GitHub issue #8650)
- Global/default database: ~/.hermes/state.db; named profiles at ~/.hermes/profiles/<name>/state.db
- Sessions with ended_at IS NULL are considered "active"
- The session_search tool uses FTS5 indexes that must be rebuilt after manual inserts
- Workflow: identify source session via session_search or direct SQLite query on sessions table (id, title, started_at, message_count ordered by started_at DESC)
- Transfer done via execute_code script: read row from sessions and messages (ordered by id), use PRAGMA table_info to derive column names, insert into target DB after checking for existing id
- Tags: hermes, sessions, profiles, database, migration; related skill: hermes-agent
- Triggers include "Move this session to profile X", "Copy this session to another profile", "Transfer session between profiles"

## Concepts
- Hermes profiles
- session transfer
- SQLite migration
- SessionDB API
- FTS5 index rebuild
- session_search tool
- execute_code
- hermes sessions import
- session management

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/<name>/state.db`

_Importance: 5 · Confidence: 1_
