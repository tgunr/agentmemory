---
type: CommandRun
title: Clean basic-memory index to 8 relations
description: Delete 757 relations from memory.db, verify watcher does not re-pollute after 30s
resource: agentmemory://observation/obs_mtg30bro_3fc375f5089e
tags: ["SQLite database cleanup", "basic-memory", "relation pruning", "watcher re-pollution", "commandrun"]
timestamp: 2026-08-30T17:26:50.768756+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

The agent purged the basic-memory SQLite index via terminal, deleting 757 of 765 relations while retaining 8 token/API-key and memory-link relations. A backup was written to /tmp/bm_before_finalclean.db prior to modification. After a 30-second idle wait with the watcher active, the count stayed at 8, confirming no re-pollution occurred.

## Facts
- Deleted 757 relations from /Users/davec/.basic-memory/memory.db, leaving 8 remaining
- Preserved relations with relation_type='**' targeting GitHub Tokens, BitBucket API Token, AI/Google/Cloudflare/Discord API keys, plus links_to memory:MEMORY_ID
- Backup created at /tmp/bm_before_finalclean.db before cleaning
- After 30s idle with watcher running and files untouched, relation count stayed at 8 — no re-pollution

## Concepts
- SQLite database cleanup
- basic-memory
- relation pruning
- watcher re-pollution

## Files
- `/Users/davec/.basic-memory/memory.db`
- `/tmp/bm_before_finalclean.db`

_Importance: 5 · Confidence: 1_
