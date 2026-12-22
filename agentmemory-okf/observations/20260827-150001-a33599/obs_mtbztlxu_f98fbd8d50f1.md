---
type: discovery
title: Session Transfer Skill Retrieved
description: Viewing session-transfer skill for Hermes profile session migration
resource: agentmemory://observation/obs_mtbztlxu_f98fbd8d50f1
tags: ["SQLite database migration", "Hermes session management", "FTS5 index rebuilding", "hermes-agent", "discovery"]
timestamp: 2026-08-27T20:46:33.790549+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

The user viewed the session-transfer skill, which provides a documented workaround for the missing hermes sessions import command. The skill explains how to locate sessions in SQLite databases and manually copy session records and messages between Hermes profile databases using Python scripts executed via execute_code.

## Facts
- Skill name: session-transfer, version 1.0.0, author Hermes Agent, license MIT
- Transfers individual sessions between Hermes profiles using SessionDB API and SQLite
- Works around missing `hermes sessions import` CLI command (GitHub issue #8650)
- Tags: hermes, sessions, profiles, database, migration; related skill: hermes-agent
- Global DB: ~/.hermes/state.db; Named profiles: ~/.hermes/profiles/<name>/state.db
- Sessions with ended_at IS NULL are active; session_search FTS5 indexes must be rebuilt after manual inserts
- Transfer workflow uses execute_code with Python sqlite3 to copy sessions and messages tables between databases

## Concepts
- SQLite database migration
- Hermes session management
- FTS5 index rebuilding
- hermes-agent

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/<name>/state.db`

_Importance: 5 · Confidence: 1_
