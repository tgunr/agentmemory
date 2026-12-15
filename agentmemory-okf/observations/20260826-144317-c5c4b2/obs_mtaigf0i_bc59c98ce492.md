---
type: file_write
title: Create session-move skill documentation
description: Defining the /session-move command specification
resource: agentmemory://observation/obs_mtaigf0i_bc59c98ce492
tags: ["Hermes profile migration", "FTS5 full-text search", "SQLite ID remapping", "session-move", "file_write"]
timestamp: 2026-08-26T19:52:38.655454+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

Created the documentation for a new Hermes skill 'session-move'. This skill allows users to migrate session data between different Hermes profiles, ensuring data integrity by remapping IDs and rebuilding search indexes.

## Facts
- Skill name: session-move
- Purpose: Moves or copies Hermes sessions between profiles and associates them with projects via cwd
- Handles message ID remapping to prevent collisions
- Triggers FTS5 index rebuilds (messages_fts, messages_fts_trigram) for searchability
- Uses session cwd to auto-associate with projects in projects.db

## Concepts
- Hermes profile migration
- FTS5 full-text search
- SQLite ID remapping
- session-move

## Files
- `/Users/davec/.hermes/shared-skills/session-move/SKILL.md`

_Importance: 5 · Confidence: 1_
