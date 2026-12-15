---
type: discovery
title: Verify wikilink reindexing in basic-memory
description: Checking SQLite relation table growth and link resolution
resource: agentmemory://observation/obs_mtg2a0ty_7e7cd634a968
tags: ["wikilink reindexing", "relational database backfill", "SQLite relation table", "graph links", "discovery"]
timestamp: 2026-08-30T17:06:23.535637+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

The user verified that the wikilink reindexing process for basic-memory worked correctly. The SQLite relation table saw a significant increase in rows, confirming that links between notes are now indexed as structured relations.

## Facts
- The relation table in /Users/davec/.basic-memory/memory.db grew from 8 rows to 744 rows.
- Relation types include '**' (representing wikilinks) and 'links_to'.
- Relation entries successfully map markdown note titles (e.g., "AI Services API Keys", "Agent Session Initialization").
- The backfill successfully processed wikilink patterns into the relational database.

## Concepts
- wikilink reindexing
- relational database backfill
- SQLite relation table
- graph links

## Files
- `/Users/davec/.basic-memory/memory.db`
- `/Users/davec/basic-memory/config/keys/API Keys and Tokens Index.md`

_Importance: 5 · Confidence: 1_
