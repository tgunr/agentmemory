---
type: discovery
title: session-organization skill viewed
description: Hermes session migration between profiles by topic or project
resource: agentmemory://observation/obs_mupwimfq_881ab645aa59
tags: ["session-organization", "Hermes profiles", "SQLite migration", "FTS5 indexes", "session transfer", "discovery"]
timestamp: 2026-10-01T19:02:31.187125+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

The agent invoked skill_view for session-organization, retrieving a skill definition for organizing and moving Hermes sessions between profiles by topic or project. The skill outlines a four-step workflow using session_search, profile verification, and execute_code for batched SQLite transfers with collision handling and FTS index rebuilding.

## Facts
- Skill name: session-organization, version 1.0.0, author: Hermes Agent, license: MIT
- Purpose: Move Hermes sessions between profiles by topic or project; umbrella for topic-based session management
- Tags: hermes, sessions, profiles, migration, organization, sqlite
- Related skills: hermes-session-hygiene, session-transfer
- Global/default database: ~/.hermes/state.db; Named profiles: ~/.hermes/profiles/<name>/state.db
- Uses FTS5 indexes that must be rebuilt after manual SQLite inserts
- Workflow: discover candidates via session_search, classify by topic, verify target profile exists, batch transfer with execute_code
- Batch transfer handles message ID collisions, skips existing sessions, commits per-session, rebuilds FTS indexes after inserts
- Platforms: linux, macos, windows

## Concepts
- session-organization
- Hermes profiles
- SQLite migration
- FTS5 indexes
- session transfer

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/<name>/state.db`

_Importance: 4 · Confidence: 1_
