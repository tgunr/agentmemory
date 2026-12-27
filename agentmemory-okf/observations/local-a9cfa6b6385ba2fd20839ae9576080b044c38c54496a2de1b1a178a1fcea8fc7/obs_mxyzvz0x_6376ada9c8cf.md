---
type: CommandRun
title: Plex library inspection via API, ffprobe, and SQLite
description: post_tool_call hook output from terminal command (task local-a9cfa6b6...)
resource: agentmemory://observation/obs_mxyzvz0x_6376ada9c8cf
tags: ["Plex Media Server API", "Plex library SQLite database", "ffprobe metadata inspection", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T17:45:55.473874+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

The terminal command extracted a Plex API token from Preferences.xml, queried the Plex server for children of library item 2260376 (the "Videos" album under artist "Tommy T"), inspected ID3 tags on the corresponding MP3 on disk, and confirmed via the Plex library SQLite database that a "Videos" album entry exists under parent 2260375. The command required sudo and was auto-approved after being flagged for combined-flag privilege escalation; it completed successfully in 2505ms.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep
- Queried http://127.0.0.1:32400/library/metadata/2260376/children with X-Plex-Token; returned two tracks: ratingKey 2260377 "When Angels Fall" and ratingKey 2260378 "You&#39;re the Dream", both under parent "Videos" (ratingKey 2260376) and grandparent artist "Tommy T" (ratingKey 2260375)
- ffprobe on /alpha/media/music/Tommy T/Videos/21 - Teenage Dream.mp3: duration=237.576000, TAG:title=Teenage Dream, TAG:artist=Tommy T, TAG:album=Videos, TAG:track=21/26, TAG:disc=1/1, TAG:album_artist=Tommy T, TAG:genre=Pop/Rock, TAG:date=2026
- SQLite query on com.plexapp.plugins.library.db found metadata_items row id=2260376, title='Videos', parent_id=2260375 (metadata_type=9 album)
- Command was flagged for sudo combined-flag privilege escalation and auto-approved by smart approval; exit_code 0, duration 2505ms, no error

## Concepts
- Plex Media Server API
- Plex library SQLite database
- ffprobe metadata inspection
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/alpha/media/music/Tommy T/Videos/21 - Teenage Dream.mp3`

_Importance: 5 · Confidence: 1_
