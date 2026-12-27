---
type: CommandRun
title: Analyzed Plex track library for orphaned tracks
description: Ran Python JSONL analysis and SQLite queries against Plex library DB
resource: agentmemory://observation/obs_my04g4pq_0be9192dc4e6
tags: ["Plex Media Server library database", "metadata_items orphaned tracks", "SQLite database query", "plex-cleanup", "commandrun"]
timestamp: 2026-12-23T12:41:20.606618+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Executed a diagnostic command to check for duplicate track paths and orphaned metadata in the Plex Media Server library. The JSONL analysis confirmed 41080 unique tracks with no duplicates. The SQLite query identified 68 tracks lacking proper parent album associations or media item records, indicating potential data integrity issues in the Plex library.

## Facts
- Command ran in /home/davec/plex-cleanup with duration 2542ms
- all_tracks_with_tags.jsonl contains 41080 rows with 41080 unique paths (no duplicates)
- SQLite DB at /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Query found 68 tracks (library_section_id=6, metadata_type=10) with missing parent_id (not type 9) or missing media_items
- Sample tracks include Back in the U.S.S.R., Things We Said Today, Let It Be, Live and Let Die, Eleanor Rigby
- Command was flagged for sudo privilege escalation and auto-approved

## Concepts
- Plex Media Server library database
- metadata_items orphaned tracks
- SQLite database query
- plex-cleanup

## Files
- `/home/davec/plex-cleanup/all_tracks_with_tags.jsonl`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
