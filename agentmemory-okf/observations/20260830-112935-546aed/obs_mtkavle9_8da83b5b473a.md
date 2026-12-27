---
type: file_write
title: Created launchd plist for basic-memory-obsidian-backfill watcher
description: RunAtLoad, KeepAlive launch agent watching vault and SQLite DB
resource: agentmemory://observation/obs_mtkavle9_8da83b5b473a
tags: ["launchd LaunchAgent", "basic-memory", "wikilink relation cleanup", "fswatch debounce", "file_write"]
timestamp: 2026-09-02T16:18:11.598230+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 6
confidence: 1
---
# Summary

A launchd LaunchAgent plist was created to run watch_and_clean.sh at load and keep it alive. The watcher monitors the basic-memory vault and SQLite database, debouncing filesystem events before invoking clean_index.py to restore the relation table to its true 8 authored edges. This works around basic-memory's WatchService re-ingesting wikilinks as relations on any .md mtime change.

## Facts
- File written: /Users/davec/Library/LaunchAgents/ai.hermes.basic-memory-obsidian-backfill.plist
- Label: ai.hermes.basic-memory-obsidian-backfill
- ProgramArguments: /bin/bash /Users/davec/.hermes/skills/basic-memory-obsidian-backfill/scripts/watch_and_clean.sh /Users/davec/.startup/basic-memory /Users/davec/.basic-memory/memory.db
- RunAtLoad true, KeepAlive true
- Logs to /Users/davec/Library/Logs/basic-memory-obsidian-backfill/watch.log
- WorkingDirectory /Users/davec
- Purpose: debounce fswatch events (3s) then run clean_index.py to restore relation table to 8 authored edges, countering basic-memory WatchService re-ingesting [[wikilinks]] as relations on any vault .md mtime change

## Concepts
- launchd LaunchAgent
- basic-memory
- wikilink relation cleanup
- fswatch debounce

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.basic-memory-obsidian-backfill.plist`

_Importance: 6 · Confidence: 1_
