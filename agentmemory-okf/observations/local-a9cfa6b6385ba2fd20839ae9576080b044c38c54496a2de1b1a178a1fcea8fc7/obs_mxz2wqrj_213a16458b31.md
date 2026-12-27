---
type: CommandRun
title: Diagnose Plex music mismatch: Three Dog Night has 6394 misattributed tracks
description: Ran diag_mismatch_fix.sh against live Plex DB and API
resource: agentmemory://observation/obs_mxz2wqrj_213a16458b31
tags: ["Plex media server", "music library mismatch", "SQLite schema mismatch", "ZFS mounts", "media scanner", "commandrun"]
timestamp: 2026-12-22T19:10:30.271530+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 7
confidence: 1
---
# Summary

The diagnostic script investigated a severe Plex music library mismatch where the "Three Dog Night" artist entry (id 1601) incorrectly owns 6394 tracks spread across dozens of unrelated folders (Singles, Unknown Artist, Compilations, Soundtrack, Disney, etc.). Two DB schema queries failed due to version differences (missing 'type' column and 'section_settings' table). Refresh API calls for test albums returned 404, and album 22960 was found to have a local:// guid rather than a proper plex:// guid, indicating a broken match. The folder distribution confirms mass misattribution rather than a simple duplicate.

## Facts
- Query for section 6 row failed: no such column 'type' in library table
- Query for section_settings failed: no such table 'section_settings'
- Artist 1601 "Three Dog Night" has guid plex://artist/5d07bbfc403c6402904a5ec9 and 6394 tracks spread across unrelated folders
- Album 22960 "#1 Hits Of Country" (artist 1601) has local://22960 guid instead of a plex:// guid
- Refresh API returned 404 for both album 2260256 (Rockin Jukebox) and album 22960
- Plex Media Scanner binary present at /usr/lib/plexmediaserver/Plex Media Scanner (5.8MB, Oct 23)
- ZFS mounts: alpha on /alpha, alpha/www on /var/www, alpha/data/mysql on /var/lib/mysql, plus photoprism and downloads media mounts
- Top folders for TDN tracks: Singles 1039, Unknown Artist 1038, Compilations 719, Various Artists 227, Soundtrack 213, Disney 60

## Concepts
- Plex media server
- music library mismatch
- SQLite schema mismatch
- ZFS mounts
- media scanner

## Files
- `/tmp/diag_mismatch_fix.sh`

_Importance: 7 · Confidence: 1_
