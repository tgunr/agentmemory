---
type: Search
title: Located PopClip data files in Application Support
description: Glob search "*opClip*" under PopClip support directory returned 4 files
resource: agentmemory://observation/obs_mxuwa2qw_0cd808dfd0e8
tags: ["PopClip", "SQLite database", "WAL journal files", "macOS Application Support", "file search", "search"]
timestamp: 2026-12-19T20:53:50.312961+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 3
confidence: 1
---
# Summary

A file search on the user's Mac located PopClip's application data, including its SQLite database (with -wal and -shm journal files) and a CloudKit assets folder. This establishes the on-disk locations needed for any future inspection or modification of PopClip's stored actions/snippets.

## Facts
- search_files with pattern "*opClip*" in "/Users/davec/Library/Application Support/PopClip" found 4 matching entries
- Files found: Data/PopClip.sqlite, Data/PopClip.sqlite-wal, Data/PopClip.sqlite-shm, Data/PopClip_ckAssets
- Search ran on device "user", target "files", limit 40; completed in 749 ms with status ok
- PopClip stores its data in a SQLite database with WAL/SHM journal files plus a CloudKit assets directory

## Concepts
- PopClip
- SQLite database
- WAL journal files
- macOS Application Support
- file search

## Files
- `/Users/davec/Library/Application Support/PopClip/Data/PopClip.sqlite`
- `/Users/davec/Library/Application Support/PopClip/Data/PopClip.sqlite-wal`
- `/Users/davec/Library/Application Support/PopClip/Data/PopClip.sqlite-shm`
- `/Users/davec/Library/Application Support/PopClip/Data/PopClip_ckAssets`

_Importance: 3 · Confidence: 1_
