---
type: CommandRun
title: Explored Hermes session directory structure
description: Listed session dumps and located SQLite databases under /home/davec/.hermes
resource: agentmemory://observation/obs_mxyki4bx_7edc00a4187b
tags: ["Hermes session storage", "SQLite database files", "request dump JSON files", "commandrun"]
timestamp: 2026-12-22T10:35:14.925420+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A post_tool_call hook inspected the Hermes session storage to understand the local directory layout. It revealed multiple per-request JSON dumps and several SQLite databases that persist session state, runs, idempotency keys, and responses, but no matching log entries were found for the project path search.

## Facts
- Terminal command ran successfully (exit_code 0, duration 655ms)
- Session directory contains large request_dump JSON files (~380-408KB each) from 2026-12-22 04:30-04:35
- Found SQLite databases: executions.db, response_store.db, sessions/state.db, runs_idempotency.db, state.db
- No .db files matched the -newermt "2026-12-22 03:30" filter
- Grep for "Users/davec/projects" in /home/davec/.hermes/logs/ returned no results

## Concepts
- Hermes session storage
- SQLite database files
- request dump JSON files

## Files
- `/home/davec/.hermes/sessions/state.db`
- `/home/davec/.hermes/response_store.db`
- `/home/davec/.hermes/cron/executions.db`
- `/home/davec/.hermes/runs_idempotency.db`
- `/home/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
