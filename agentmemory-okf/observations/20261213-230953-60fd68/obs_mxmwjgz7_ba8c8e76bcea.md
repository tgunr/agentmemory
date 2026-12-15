---
type: CommandRun
title: Rebuild SQLite FTS index
description: Maintenance of messages_fts in state.db
resource: agentmemory://observation/obs_mxmwjgz7_ba8c8e76bcea
tags: ["SQLite FTS", "Full-Text Search", "database maintenance", "commandrun"]
timestamp: 2026-12-14T06:38:59.251860+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The Full-Text Search (FTS) index for the messages table in the Hermes state database was rebuilt to ensure search integrity. A verification query confirmed that records matching 'epoxy flange' are correctly indexed and retrievable.

## Facts
- Command executed: rebuild FTS index in ~/.hermes/state.db
- Verified rebuild by searching for 'epoxy flange'
- Search returned rowids: 50441, 50452, 259483

## Concepts
- SQLite FTS
- Full-Text Search
- database maintenance

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
