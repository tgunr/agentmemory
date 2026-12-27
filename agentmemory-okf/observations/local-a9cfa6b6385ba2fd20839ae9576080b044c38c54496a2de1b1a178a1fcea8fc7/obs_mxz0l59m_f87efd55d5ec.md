---
type: CommandRun
title: Plex SQLite query failed on track tag subquery
description: Read-only inspection of Plex library database for album/track metadata and tags
resource: agentmemory://observation/obs_mxz0l59m_f87efd55d5ec
tags: ["SQLite database query", "Plex Media Server library schema", "SQL subquery alias error", "commandrun"]
timestamp: 2026-12-22T18:05:29.962038+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only SQLite query was run against the Plex Media Server library database to inspect album 2595 and track 2596 metadata, taggings, and tags. The album-side queries succeeded, revealing the Kill Bill soundtrack and its 31 mood tags, but the track-side tags subquery failed due to an undefined table alias (tg) in a nested SELECT, causing the overall command to exit with code 1. The sudo invocation was auto-approved despite a privilege-escalation flag.

## Facts
- Command used sudo sqlite3 -readonly against com.plexapp.plugins.library.db
- Query failed with SQL error: no such column: tg.metadata_item_id in the track 2596 tags subquery
- Album 2595 is "Kill Bill Vol. 1 Original Soundtrack (PA Version)", parent_id 1601, metadata_type 9
- Track 2596 is "Bang Bang (My Baby Shot Me Down)", parent_id 2595, metadata_type 10
- Album 2595 has 31 taggings with mood tags (Earnest, Poignant, Reflective, etc.) and one mbid tag
- Track 2596 has one tagging (id 11357) but its tags query errored before returning results
- Command was flagged for sudo combined-flag privilege escalation and auto-approved
- Duration was 1139ms, exit code 1

## Concepts
- SQLite database query
- Plex Media Server library schema
- SQL subquery alias error

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
