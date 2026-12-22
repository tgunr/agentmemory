---
type: CommandRun
title: Inspected Hermes session databases and session directory
description: Listed SQLite tables and counted 2053 session dump files
resource: agentmemory://observation/obs_mxxxa5ry_a3c701004f68
tags: ["sqlite3 database inspection", "Hermes session storage", "request dump logging", "commandrun"]
timestamp: 2026-12-21T23:45:12.382881+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the Hermes local storage by listing SQLite tables in sessions.db and shared-state.db and counting session files in ~/.hermes/sessions. The output shows hosted_room_* database tables and 2053 JSON request dump files, indicating persistent session logging for a Hermes-based agent system. No errors occurred.

## Facts
- Command queried ~/.hermes/sessions.db and ~/.hermes/shared-state.db with sqlite3 .tables
- Database tables include hosted_room_events, hosted_room_policy_publications, hosted_room_gateway_handoffs, hosted_room_policy_threads, hosted_room_legacy_imports, hosted_room_policy_transcript, hosted_room_links, hosted_room_policy_transcript_state, hosted_room_owed_revokes, hosted_room_policy_watermarks
- ~/.hermes/sessions contains 2053 request_dump_*.json files
- Session dump filenames embed timestamps and IDs, e.g. request_dump_20260928_073419_a59040_20261218_063246_344914.json
- Command completed successfully with exit code 0 and no error in 275 ms
- Task ID: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45

## Concepts
- sqlite3 database inspection
- Hermes session storage
- request dump logging

## Files
- `~/.hermes/sessions.db`
- `~/.hermes/shared-state.db`
- `~/.hermes/sessions/`

_Importance: 3 · Confidence: 1_
