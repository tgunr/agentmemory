---
type: CommandRun
title: SQLite query on message history database
description: queried state.db for active messages in a conversation session
resource: agentmemory://observation/obs_mxw1l103_5bd7f14b26dc
tags: ["sqlite3 database query", "message history", "conversation session", "commandrun"]
timestamp: 2026-12-20T16:10:05.523119+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 3
confidence: 1
---
# Summary

A terminal command queried the Hermes state SQLite database to retrieve active messages for a specific conversation session. The query returned 15 rows showing message IDs, roles (user, assistant, tool), and content lengths, completing successfully with exit code 0. This inspection of message history helps understand the conversation structure and content distribution.

## Facts
- Tool used: terminal running sqlite3 against /home/davec/.hermes/state.db
- Query: select id, role, length(content) from messages where session_id='local-58fd568834fde3156e22263aad067203a99c3a85e37c5b746024abdc453d8afd' and active=1 order by display_order, id
- Exit code: 0, status: ok, no error
- Result contains 15 message rows with IDs ranging from 305883 to 305934
- Message roles include user, assistant, and tool; content lengths vary from 0 to 14500 bytes

## Concepts
- sqlite3 database query
- message history
- conversation session

## Files
- `/home/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
