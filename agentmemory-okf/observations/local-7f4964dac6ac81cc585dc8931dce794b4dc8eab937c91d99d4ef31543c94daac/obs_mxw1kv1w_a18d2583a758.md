---
type: CommandRun
title: SQLite query on Hermes session database
description: Searched sessions by ID prefix local-58fd in state.db
resource: agentmemory://observation/obs_mxw1kv1w_a18d2583a758
tags: ["SQLite database query", "terminal command execution", "session state management", "commandrun"]
timestamp: 2026-12-20T16:09:57.812755+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 3
confidence: 1
---
# Summary

A terminal command queried the Hermes state database to find a session matching ID prefix local-58fd. The query returned one session with title "Identify unique AI monetization opportunity", located in /home/davec, containing 14 messages. The operation completed without errors.

## Facts
- Executed sqlite3 query against /home/davec/.hermes/state.db via terminal
- Query selected id, title, cwd, message_count from sessions where id like 'local-58fd%'
- Found one session: local-58fd568834fde3156e22263aad067203a99c3a85e37c5b746024abdc453d8afd
- Session title: "Identify unique AI monetization opportunity", cwd: /home/davec, message_count: 14
- Command completed successfully with exit code 0 in 108ms

## Concepts
- SQLite database query
- terminal command execution
- session state management

## Files
- `/home/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
