---
type: CommandRun
title: Query Hermes state.db sessions table schema and recent sessions
description: Inspected SQLite database at /home/davec/.hermes/state.db
resource: agentmemory://observation/obs_mxyln8g6_48f38d25d7b3
tags: ["SQLite sessions schema", "Hermes state database", "session tracking", "commandrun"]
timestamp: 2026-12-22T11:07:13.158753+00:00
source: agentmemory
session_id: local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36
importance: 3
confidence: 1
---
# Summary

Ran sqlite3 against the Hermes state database to inspect the sessions table schema and list the 10 most recent sessions. The schema includes session metadata, token accounting, and billing fields. Recent sessions cover a mix of tasks including YouTube playlist download, permission error fix, PopClip info, nightly index, API key location, and memory mirroring.

## Facts
- Database path: /home/davec/.hermes/state.db
- sessions table has columns: id, source, user_id, model, model_config, system_prompt, parent_session_id, started_at, ended_at, end_reason, message_count, tool_call_count, input_tokens, output_tokens, cache_read_tokens, cache_write_tokens, reasoning_tokens, cwd, billing_provider
- Retrieved 10 most recent sessions by rowid, including titles like "Download YouTube music playlist to /Volumes/alpha/media/newmusic", "Fix Permission denied Errno 13 error", "ping", "PopClip information", "nightly-okf-index", "Locate HERMES_API_KEY", "agentmemory-okf-mirror", "hermes-conversations-okf-mirror", "Update Hernes"
- Command exited successfully (exit_code 0, no error)

## Concepts
- SQLite sessions schema
- Hermes state database
- session tracking

## Files
- `/home/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
