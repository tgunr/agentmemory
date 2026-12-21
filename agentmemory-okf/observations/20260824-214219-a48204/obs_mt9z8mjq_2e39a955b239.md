---
type: discovery
title: Session transfer skill retrieved
description: Viewing session-transfer skill details for Hermes profile migration
resource: agentmemory://observation/obs_mt9z8mjq_2e39a955b239
tags: ["SQLite database migration", "Hermes profiles", "session transfer", "hermes sessions import workaround", "FTS5 index rebuild", "discovery"]
timestamp: 2026-08-26T10:54:42.467585+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 4
confidence: 1
---
# Summary

Viewed the session-transfer skill which provides a SQLite-based workaround for the missing `hermes sessions import` command (GitHub issue #8650). The skill enables moving individual sessions between Hermes profiles by directly copying session records and messages from ~/.hermes/state.db or profile-specific state.db files using execute_code. It includes instructions for identifying source sessions, inserting into target databases, and rebuilding FTS5 indexes after manual inserts.

## Facts
- Skill name: session-transfer, version 1.0.0, author: Hermes Agent, license: MIT
- Platforms: linux, macos, windows; tags: hermes, sessions, profiles, database, migration; related skill: hermes-agent
- Workaround for missing `hermes sessions import` CLI command (GitHub issue #8650)
- Global database: ~/.hermes/state.db; named profile databases: ~/.hermes/profiles/<name>/state.db
- Active sessions have ended_at IS NULL; FTS5 indexes must be rebuilt after manual inserts
- Transfer workflow uses execute_code with Python sqlite3 to copy session and message rows between databases
- Example session ID: 20260706_175108_cf5f08

## Concepts
- SQLite database migration
- Hermes profiles
- session transfer
- hermes sessions import workaround
- FTS5 index rebuild

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/<name>/state.db`

_Importance: 4 · Confidence: 1_
