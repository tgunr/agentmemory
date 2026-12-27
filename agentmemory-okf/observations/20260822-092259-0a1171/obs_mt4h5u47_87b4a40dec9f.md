---
type: CommandRun
title: Queried Hermes state database for sampled user messages
description: Terminal command run against ~/.hermes/state.db
resource: agentmemory://observation/obs_mt4h5u47_87b4a40dec9f
tags: ["SQLite database query", "Hermes state database", "message filtering", "memory sampling", "commandrun"]
timestamp: 2026-08-22T14:29:48.341132+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 3
confidence: 1
---
# Summary

The agent ran a SQLite query against the Hermes state database to sample 30 random user messages for analysis or compression purposes, applying length and content filters to exclude system echoes and status messages. The output shows message previews ranging from 27 to 218 characters in length.

## Facts
- Executed sqlite3 query on ~/.hermes/state.db selecting 30 random user messages
- Filtered messages by content length between 25 and 220 characters
- Excluded messages containing 'Parked', 'Holding', 'COMPACTION', 'scaffold', or '[>['
- Returned truncated content (first 200 chars) and full length for each message
- Exit code was 0 with no errors

## Concepts
- SQLite database query
- Hermes state database
- message filtering
- memory sampling

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
