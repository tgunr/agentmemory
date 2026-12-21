---
type: CommandRun
title: Migrated Claude Code session to Hermes state database
description: Copied session 20261002_011838_908e51 and 60 messages from cc profile to hermes state.db
resource: agentmemory://observation/obs_muqliif0_9afd68230000
tags: ["SQLite database migration", "session data copy", "FTS index rebuild", "ID collision remapping", "commandrun"]
timestamp: 2026-10-02T06:42:16.378236+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 6
confidence: 1
---
# Summary

Python script copied a Claude Code session and its 60 messages from the cc profile database into the main Hermes state database. It created consistent backups via the sqlite3 backup API, handled potential message ID collisions by offsetting IDs, inserted the session row and all messages, then rebuilt both FTS indexes. The operation completed successfully in ~17 seconds.

## Facts
- Source DB: /Users/davec/.hermes/profiles/cc/state.db
- Target DB: /Users/davec/.hermes/state.db
- Session ID: 20261002_011838_908e51
- Session has 62 columns, 60 messages copied
- Backups created at /tmp/cc-state-20261002_014158.db (77MB) and /tmp/hermes-state-20261002_014158.db (920MB)
- Message ID collision remapping applied if source IDs overlap target max ID
- FTS tables messages_fts and messages_fts_trigram rebuilt after insert
- Execution duration: 17.39 seconds, exit code 0

## Concepts
- SQLite database migration
- session data copy
- FTS index rebuild
- ID collision remapping

## Files
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/state.db`
- `/tmp/cc-state-20261002_014158.db`
- `/tmp/hermes-state-20261002_014158.db`

_Importance: 6 · Confidence: 1_
