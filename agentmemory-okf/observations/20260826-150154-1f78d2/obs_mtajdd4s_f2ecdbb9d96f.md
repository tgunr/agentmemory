---
type: FileRead
title: Loaded "session-organization" skill for moving Hermes sessions across profiles
description: Skill doc describing topic/project-based session clustering and SQLite transfer workflow
resource: agentmemory://observation/obs_mtajdd4s_f2ecdbb9d96f
tags: ["Hermes session organization", "profile migration", "SQLite session transfer", "FTS5 index rebuild", "session_search", "topic clustering", "fileread"]
timestamp: 2026-08-26T20:18:15.865965+00:00
source: agentmemory
session_id: 20260826_150154_1f78d2
importance: 5
confidence: 1
---
# Summary

The agent viewed the session-organization skill, which documents how to move Hermes conversation sessions between profiles by topic or project. It captures the critical mechanics: profile DB paths, FTS5 index rebuild requirements, profile-scoped session_search behavior, and a per-session-commit SQLite transfer pattern with message ID collision remapping. This matters because manual SQLite inserts without FTS rebuilds or ID remapping would silently break search and corrupt message ordering.

## Facts
- Skill name: session-organization, version 1.0.0, author "Hermes Agent", license MIT, platforms linux/macos/windows
- Tags: hermes, sessions, profiles, migration, organization, sqlite; related skills: hermes-session-hygiene, session-transfer
- Umbrella skill for topic-based session management, not single-session ad-hoc transfers
- Profile DB locations: global/default at ~/.hermes/state.db; named profiles at ~/.hermes/profiles/<name>/state.db
- Global default maps to ~/.hermes/state.db, NOT profiles/default/state.db
- session_search only searches the active profile unless profile="<name>" is passed
- session_search uses FTS5 indexes that must be rebuilt after manual SQLite inserts
- Workflow: (1) discover candidates via session_search with domain keyword OR queries, limit=50, sort="newest"; (2) classify by topic using title keywords, model/provider switches, previews; (3) verify target profile DB exists via os.path.exists on profiles/<name>/state.db; (4) batch transfer with execute_code
- Batch transfer script must: open source and target SQLite DBs, check target MAX(id) on messages for collisions, skip sessions already present in target, remap colliding message IDs, insert session + messages, commit per session so partial progress survives interruption, then rebuild FTS indexes
- Output was truncated mid-script (sqlite3/Path-based example using row_factory=sqlite3.Row)

## Concepts
- Hermes session organization
- profile migration
- SQLite session transfer
- FTS5 index rebuild
- session_search
- topic clustering

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/<name>/state.db`

_Importance: 5 · Confidence: 1_
