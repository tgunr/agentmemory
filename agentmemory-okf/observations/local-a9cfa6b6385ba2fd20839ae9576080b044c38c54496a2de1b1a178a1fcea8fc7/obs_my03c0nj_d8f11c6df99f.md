---
type: CommandRun
title: Plex DB query: "Various" artists and track counts in music library
description: Queried com.plexapp.plugins.library.db for library_section_id=6
resource: agentmemory://observation/obs_my03c0nj_d8f11c6df99f
tags: ["Plex Media Server", "SQLite library database", "Various Artists fragmentation", "metadata_items", "commandrun"]
timestamp: 2026-12-23T12:10:09.103563+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

Queried the Plex media server library database to identify "Various"-named artists and their track counts in the music library (section 6). Found 5 artist entries (3 "Various Artists" plus "Various Mixed By Sasha" and "Various Cruelties") containing 57 tracks total. Useful for diagnosing duplicate/fragmented "Various Artists" entries.

## Facts
- Database: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- library_section_id=6 is the music library
- 5 artist entries (metadata_type=8) match lower(title) LIKE '%various%': IDs 47816, 17931, 12360, 12083, 29213
- Artist titles: "Various Artists" (3 entries), "Various Mixed By Sasha", "Various Cruelties"
- 57 tracks (metadata_type=10) exist under albums of these artists
- Command ran read-only via sudo sqlite3 and completed successfully (exit code 0)

## Concepts
- Plex Media Server
- SQLite library database
- Various Artists fragmentation
- metadata_items

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
