---
type: file_write
title: watch_and_clean.sh vault watcher script created
description: basic-memory-obsidian-backfill scripts directory
resource: agentmemory://observation/obs_mtg5rjpf_03d872ba452c
tags: ["file system watcher", "SQLite relation index", "wikilink re-ingestion", "debounce pattern", "file_write"]
timestamp: 2026-08-30T18:43:59.997568+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

A shell watcher script was written that monitors a basic-memory Obsidian vault for markdown changes via fswatch. On .md file events it debounces 3 seconds, then invokes clean_index.py to re-ingest wikilinks as SQLite relations, cleaning only when the index exceeds 8 true relations. This keeps the relation index synced with authored edges without modifying vault files.

## Facts
- Wrote watch_and_clean.sh (1679 bytes) to /Users/davec/.hermes/skills/basic-memory-obsidian-backfill/scripts/watch_and_clean.sh
- Script uses fswatch to watch a vault for .md file changes (Created, Updated, Renamed, Removed events)
- Debounces 3 seconds before running clean_index.py against the SQLite database
- Default DB path is ~/.basic-memory/memory.db; vault path is required argument
- Cleaner only runs if index has grown past 8 true relations; only touches DB, never vault files
- Requires fswatch (brew install fswatch) and clean_index.py in the same script directory

## Concepts
- file system watcher
- SQLite relation index
- wikilink re-ingestion
- debounce pattern

## Files
- `/Users/davec/.hermes/skills/basic-memory-obsidian-backfill/scripts/watch_and_clean.sh`

_Importance: 5 · Confidence: 1_
