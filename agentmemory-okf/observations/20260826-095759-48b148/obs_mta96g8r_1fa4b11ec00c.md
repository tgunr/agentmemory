---
type: CommandRun
title: Inspected Hermes gateway logs for connection errors
description: Tail of gateway.log and gateway.error.log filtered for error/failure keywords
resource: agentmemory://observation/obs_mta96g8r_1fa4b11ec00c
tags: ["log inspection", "bluebubbles connection failure", "SQLite WAL-reset corruption bug", "Hermes gateway", "commandrun"]
timestamp: 2026-08-26T15:32:57.140999+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to tail gateway.log and gateway.error.log, filtering for errors. The logs show bluebubbles failing to connect to localhost:1234 across multiple reconnection attempts with increasing backoff, while email connected fine. SQLite WAL-reset vulnerability warnings and an unrecovered pending bluebubbles DM message were also present.

## Facts
- Bluebubbles platform repeatedly cannot reach server at http://localhost:1234: All connection attempts failed
- Email adapter connected successfully (IMAP and SMTP tests passed; 192 existing messages skipped)
- Bluebubbles reconnection attempts use exponential backoff (attempts 2-4 shown, next retry up to 240s)
- SQLite 3.47.1 linked in state.db, cron/executions.db, and kanban.db is vulnerable to WAL-reset corruption bug
- Pending message for agent:main:bluebubbles:dm:any;-;+193****0811 could not be recovered (no session_id); text preserved in pending-685bd3f745fb49a58f27fcc249ee6b48.json
- Gateway previously exited with code 1 on signal-initiated shutdown so systemd Restart=on-failure can revive it

## Concepts
- log inspection
- bluebubbles connection failure
- SQLite WAL-reset corruption bug
- Hermes gateway

## Files
- `/Users/davec/.hermes/logs/gateway.log`
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/Users/davec/.hermes/pending_messages/pending-685bd3f745fb49a58f27fcc249ee6b48.json`

_Importance: 5 · Confidence: 1_
