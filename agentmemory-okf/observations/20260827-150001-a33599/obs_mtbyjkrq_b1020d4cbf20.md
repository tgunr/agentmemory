---
type: FileRead
title: Viewed session-transfer skill for Hermes profile migration
description: skill_view name=session-transfer
resource: agentmemory://observation/obs_mtbyjkrq_b1020d4cbf20
tags: ["SQLite session migration", "Hermes profiles database", "hermes sessions import workaround", "fileread"]
timestamp: 2026-08-27T20:10:46.116905+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the session-transfer skill, which documents moving or copying a single Hermes session between profiles using direct SQLite manipulation. This addresses the missing `hermes sessions import` CLI command tracked in GitHub issue #8650, providing database paths and a Python-based transfer workflow.

## Facts
- Skill name: session-transfer, version 1.0.0, author: Hermes Agent, license: MIT
- Transfers individual sessions between Hermes profiles using SessionDB API and SQLite
- Works around missing `hermes sessions import` command (GitHub issue #8650)
- Global database: ~/.hermes/state.db; named profiles: ~/.hermes/profiles/<name>/state.db
- Active sessions have ended_at IS NULL; session_search uses FTS5 indexes needing rebuild after manual inserts
- Transfer workflow reads session and message rows from source DB via sqlite3, inserts into target DB
- Tags: hermes, sessions, profiles, database, migration; related skill: hermes-agent

## Concepts
- SQLite session migration
- Hermes profiles database
- hermes sessions import workaround

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/<name>/state.db`

_Importance: 4 · Confidence: 1_
