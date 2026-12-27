---
type: file_write
title: Created clean_index.py SQLite relation cleanup script
description: basic-memory-obsidian-backfill skills directory
resource: agentmemory://observation/obs_mtg5riyi_8ee4cb3f70c4
tags: ["SQLite relation table cleanup", "basic-memory wikilink re-ingestion", "Python database maintenance script", "file_write"]
timestamp: 2026-08-30T18:43:59.031199+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

A Python cleanup script was written to restore basic-memory's SQLite relation table to its true authored edges by removing synthetic rows derived from [[wikilink]] re-ingestion. It enforces an exact allowlist of 8 original relations and prints before/after counts. This matters because the file-watcher otherwise pollutes the relation table with derived wikilink edges.

## Facts
- Wrote /Users/davec/.hermes/skills/basic-memory-obsidian-backfill/scripts/clean_index.py (1811 bytes)
- Script deletes synthetic relation rows from basic-memory SQLite DB, keeping only 8 authored relations by exact (relation_type, to_name) allowlist
- Allowlist covers 6 '**' relations (tokens/keys) and 2 'links_to' relations
- No-ops if relation count is already 8 or fewer; accepts db path via argv or BASIC_MEMORY_DB env var, defaults to ~/.basic-memory/memory.db
- Write verified: dirs_created=true, lint status ok

## Concepts
- SQLite relation table cleanup
- basic-memory wikilink re-ingestion
- Python database maintenance script

## Files
- `/Users/davec/.hermes/skills/basic-memory-obsidian-backfill/scripts/clean_index.py`

_Importance: 5 · Confidence: 1_
