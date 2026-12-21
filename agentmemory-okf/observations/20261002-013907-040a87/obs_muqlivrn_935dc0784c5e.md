---
type: CommandRun
title: Migrate session data between Hermes state DBs
description: Moved session 20261002_011838_908e51 from the CC profile DB to the default state DB and cleaned the source.
resource: agentmemory://observation/obs_muqlivrn_935dc0784c5e
tags: ["SQLite migration", "session_model_usage", "FTS rebuild", "profile_name", "database cleanup", "commandrun"]
timestamp: 2026-10-02T06:42:33.681490+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 6
confidence: 1
---
# Summary

A Python sqlite3 migration moved the selected session into the default profile database by copying usage rows, updating the session profile, and deleting the source records. The source FTS indexes were rebuilt after deletion. The operation completed successfully with no duplicate usage rows inserted.

## Facts
- Ran a Python sqlite3 script via execute_code to migrate session 20261002_011838_908e51 from /Users/davec/.hermes/profiles/cc/state.db to /Users/davec/.hermes/state.db.
- Set the target sessions.profile_name to 'default' for that session ID.
- Copied 4 session_model_usage rows from source to target after checking target primary keys; target PK columns were session_id, model, billing_provider, billing_base_url, billing_mode, and task.
- Deleted 60 messages, 4 session_model_usage rows, and 1 session record from the source database.
- Rebuilt source FTS indexes messages_fts and messages_fts_trigram; script exited 0 in 1.05 seconds.

## Concepts
- SQLite migration
- session_model_usage
- FTS rebuild
- profile_name
- database cleanup

## Files
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/state.db`

_Importance: 6 · Confidence: 1_
