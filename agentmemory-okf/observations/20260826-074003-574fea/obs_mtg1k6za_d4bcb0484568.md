---
type: CommandRun
title: Hermes sessions CLI help and session environment variables inspected
description: Ran `hermes sessions --help` and grepped env for HERMES_SESSION variables
resource: agentmemory://observation/obs_mtg1k6za_d4bcb0484568
tags: ["CLI session management", "SQLite session store", "Hermes CLI", "commandrun"]
timestamp: 2026-08-30T16:46:18.451269+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

Inspected the Hermes sessions subcommand help to understand available session management operations, and checked current session-related environment variables to identify the active desktop session context. This reveals the CLI surface for session lifecycle management and the env vars that track the current Hermes session.

## Facts
- `hermes sessions` manages the SQLite session store with subcommands: list, export, delete, prune, archive, optimize, clean-markers, optimize-storage, repair, repair-routing, recover, stats, rename, pin, unpin, pinned, retitle-skills, browse, import
- Environment variables observed: HERMES_SESSION_SOURCE=desktop, HERMES_UI_SESSION_ID=23b06d79, HERMES_SESSION_KEY=*** (redacted), plus empty HERMES_SESSION_CHAT_ID, HERMES_SESSION_MESSAGE_ID, HERMES_SESSION_USER_NAME, HERMES_SESSION_SCOPE_ID, HERMES_SESSION_THREAD_ID, HERMES_SESSION_CHAT_NAME, HERMES_SESSION_USER_ID
- Command exit code was 0; no errors encountered

## Concepts
- CLI session management
- SQLite session store
- Hermes CLI

## Files
- `hermes`

_Importance: 4 · Confidence: 1_
