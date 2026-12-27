---
type: CommandRun
title: Plex album "Leave One Light On" scan found no match
description: Diagnostic shell command querying Plex token, activities, SQLite library DB, and journalctl
resource: agentmemory://observation/obs_mxyx4ot0_0dce485b9a56
tags: ["Plex Media Server", "metadata matching / agent matching", "SQLite database query", "journalctl log analysis", "commandrun"]
timestamp: 2026-12-22T16:28:43.284702+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command was run to investigate why the Plex album "Leave One Light On" was not being matched. It confirmed 118 albums with posters in the library database, and journal logs show the scanner processed the album directory, found 4 candidate matches, but ultimately accepted none (matched: 0). The closest title candidates were "Leave a Light On" and "Leave The Light On" with distances around 0.22-0.30, indicating a likely metadata/agent matching issue rather than a database or poster problem.

## Facts
- PlexOnlineToken extracted from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml and used to query http://127.0.0.1:32400/activities (returned empty)
- SQLite query on com.plexapp.plugins.library.db: metadata_type=9 AND parent_id=2260018 returned count=118, sum(user_thumb_url LIKE 'metadata://%')=118
- Journal shows library updater requested section 6 update for /alpha/media/music/Rockin Jukebox/Leave One Light On
- Scanner found 4 match results for the album, but "[Album] Considering match of album 'Leave One Light On' (matched: 0)" repeated six times — no match was accepted
- Closest match distances: "Leave a Light On" 0.300000 / 0.217567, "Leave The Light On" 0.266667, "Storm in my heart" 0.655627

## Concepts
- Plex Media Server
- metadata matching / agent matching
- SQLite database query
- journalctl log analysis

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
