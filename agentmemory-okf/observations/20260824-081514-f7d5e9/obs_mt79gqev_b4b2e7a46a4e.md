---
type: CommandRun
title: List Hermes profiles directory structure
description: mcp__desktop_commander__list_directory at /Users/davec/.hermes/profiles depth 2
resource: agentmemory://observation/obs_mt79gqev_b4b2e7a46a4e
tags: ["Hermes profiles directory structure", "SQLite database files (projects.db, state.db)", "configuration backup files", "CNC migration", "commandrun"]
timestamp: 2026-08-24T13:17:38.355536+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

Listed the Hermes profiles directory to understand the multi-profile structure. Each profile (ai, cc, default, develop) contains similar configuration and SQLite database files, indicating a shared architecture across profiles. The cc profile shows evidence of a CNC migration with backup database files, suggesting schema changes have occurred.

## Facts
- Path listed: /Users/davec/.hermes/profiles
- Profiles found include: ai, cc, default, develop
- Each profile contains config.yaml, projects.db, state.db, SOUL.md, auth.json, auth.lock
- cc profile has pre-cnc-migration backup files for projects.db and state.db
- config.yaml.b[REDACTED_SECRET] files appear in ai, cc, and develop profiles
- Output was truncated after develop directory listing

## Concepts
- Hermes profiles directory structure
- SQLite database files (projects.db, state.db)
- configuration backup files
- CNC migration

## Files
- `/Users/davec/.hermes/profiles`

_Importance: 5 · Confidence: 1_
