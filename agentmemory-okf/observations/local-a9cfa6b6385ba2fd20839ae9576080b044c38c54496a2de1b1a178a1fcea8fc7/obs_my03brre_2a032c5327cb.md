---
type: CommandRun
title: Queried Plex Media Server SQLite library database
description: Inspected library section 6 (Music) and table row counts via readonly sqlite3
resource: agentmemory://observation/obs_my03brre_2a032c5327cb
tags: ["SQLite", "Plex Media Server", "library database", "section_locations", "metadata_item_settings", "commandrun"]
timestamp: 2026-12-23T12:09:57.578852+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A readonly SQLite inspection of the Plex Media Server library database was run to count settings, playlists, and views, and to dump library section 6 and its locations. The results confirm section 6 is a Music library rooted at /alpha/media/music using the Plex Music agent. The command completed successfully with exit code 0 and was auto-approved despite involving sudo privilege escalation.

## Facts
- Database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- metadata_item_settings count: 1807
- play_queue_generators count: 216
- metadata_item_views count: 1200
- library_section id=6: Music, language en-US, agent tv.plex.agents.music, scanner Plex Music, public=1, uuid 9721b704-ce27-411d-9fdd-d8a9cfbbe50a
- section_location for section 6: root_path /alpha/media/music, available 1, scanned_at 1797968109
- Command exit code 0; auto-approved despite sudo combined-flag privilege escalation flag

## Concepts
- SQLite
- Plex Media Server
- library database
- section_locations
- metadata_item_settings

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
