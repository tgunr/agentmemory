---
type: CommandRun
title: Queried Hermes state.db for recent sessions
description: Python script connected read-only to ~/.hermes/state.db and listed sessions with messages after 2026-10-06 12:00
resource: agentmemory://observation/obs_muxu9zlt_3fc10331ae24
tags: ["SQLite database query", "Hermes state database", "session/message data model", "commandrun"]
timestamp: 2026-10-07T08:21:58.528136+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 5
confidence: 1
---
# Summary

A Python script was executed to inspect the Hermes default profile SQLite database (~/.hermes/state.db) in read-only mode. It retrieved sessions with message activity after October 6, 2026 12:00 UTC, showing recent conversation activity including an imgtagplus error session, a hermes.polymicro.net URL discussion, and several automated cron mirror/index sessions.

## Facts
- Connected to SQLite database at ~/.hermes/state.db using URI mode=ro (read-only)
- Query joined sessions and messages tables, grouped by session id, having MAX(m.timestamp) > cutoff of 2026-10-06 12:00
- Returned 7 sessions ordered by latest message timestamp descending (LIMIT 14 not reached)
- Top session: id 20261006_035053_a8bfca titled "imgtagplus error" with 273 messages, latest at 10-07 03:21
- Session id 20261006_211759_b05d16 about @url:https://hermes.polymicro.net had 746 messages, latest at 10-06 22:33
- Several cron_ prefixed sessions for okf-index, agentmemory-okf-mirror, and hermes-conversations-okf-mirror from Oct 07 03:00-03:18
- Exit code 0, no errors

## Concepts
- SQLite database query
- Hermes state database
- session/message data model

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
