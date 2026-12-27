---
type: CommandRun
title: List Hermes profiles and state databases
description: Terminal command listing ~/.hermes/profiles/ and state.db files
resource: agentmemory://observation/obs_mxxx84ui_7fe5f81046f8
tags: ["Hermes CLI profiles", "SQLite state database", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T23:43:37.866708+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

The terminal command listed Hermes profile directories and state database files, revealing 8 profiles (ctc, default, desktop, develop, documents, free, mini, systems), each with their own state.db, plus a root state.db at ~/.hermes/state.db. This shows the Hermes application uses per-profile SQLite state databases for configuration or data storage.

## Facts
- Profiles found: ctc, default, desktop, develop, documents, free, mini, systems
- Each profile directory under ~/.hermes/profiles/ contains a state.db file
- Root state.db exists at ~/.hermes/state.db
- Home directory is /Users/davec
- Command exit code was 0, status ok

## Concepts
- Hermes CLI profiles
- SQLite state database
- terminal command execution

## Files
- `/Users/davec/.hermes/profiles/ctc/state.db`
- `/Users/davec/.hermes/profiles/default/state.db`
- `/Users/davec/.hermes/profiles/desktop/state.db`
- `/Users/davec/.hermes/profiles/develop/state.db`
- `/Users/davec/.hermes/profiles/documents/state.db`
- `/Users/davec/.hermes/profiles/free/state.db`
- `/Users/davec/.hermes/profiles/mini/state.db`
- `/Users/davec/.hermes/profiles/systems/state.db`
- `/Users/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
