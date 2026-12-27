---
type: CommandRun
title: SSH diagnostic on Plex server for media library inspection
description: Ran Plex SQLite query, iTunes directory listing, mtime, and xattr checks on pve.local
resource: agentmemory://observation/obs_my21bh5c_0a3de1b3c05a
tags: ["Plex Media Server SQLite library database", "iTunes media library directory structure", "extended attributes user.protected", "SSH remote diagnostics", "commandrun"]
timestamp: 2026-12-24T20:49:16.944468+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 4
confidence: 1
---
# Summary

An SSH command was executed on pve.local to inspect Plex library sections and iTunes media directory metadata. The Plex SQLite query failed due to a missing 'type' column in library_sections, but the iTunes directory listing, directory mtimes, and xattr checks succeeded, revealing plex-owned music directories from June 2022 with mode 2775.

## Facts
- SSH target: root@pve.local with ConnectTimeout=8
- Plex DB path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- SQLite query failed: "no such column: type" on library_sections table
- iTunes directory /alpha/media/itunes/ owned by plex:plex, total 553281 blocks
- Music directories under /alpha/media/itunes/Music/Media.localized/Music/ are dated June 2022, owned by plex:plex, mode 2775
- iTunes library files present: iTunes Library.itl, iTunes Music Library.xml, iTunes Library Extras.itdb, iTunes Library Genius.itdb

## Concepts
- Plex Media Server SQLite library database
- iTunes media library directory structure
- extended attributes user.protected
- SSH remote diagnostics

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/alpha/media/itunes/Music/Media.localized/Music`

_Importance: 4 · Confidence: 1_
