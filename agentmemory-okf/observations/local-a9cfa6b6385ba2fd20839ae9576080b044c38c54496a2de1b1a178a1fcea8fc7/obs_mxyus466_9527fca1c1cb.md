---
type: CommandRun
title: Plex media library directory listing and activity check
description: Ran shell command listing Rockin Jukebox music/archive dirs and querying Plex activities API
resource: agentmemory://observation/obs_mxyus466_9527fca1c1cb
tags: ["Plex Media Server", "metadata update", "PlexOnlineToken", "音楽ライブラリ管理", "commandrun"]
timestamp: 2026-12-22T15:22:57.438957+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Rockin Jukebox music directory and its untagged backup, confirmed both contain 118 items, extracted the Plex authentication token from the server preferences file, and queried the Plex activities endpoint to reveal ongoing metadata updates for several music artists.

## Facts
- Command listed /alpha/media/music/Rockin Jukebox excluding .mp3 files, showing 120 entries total
- Music directory contains 118 items; archive backup directory /alpha/media/archive/Rockin Jukebox (untagged backup 2026-12-22) also contains 118 items
- PlexOnlineToken extracted from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep
- Plex activities API at http://127.0.0.1:32400/activities returned metadata update tasks for Béla Fleck & The Flecktones, Five For Fighting, and Flatt & Scruggs
- Command completed in 1257ms with exit code 0 and no error

## Concepts
- Plex Media Server
- metadata update
- PlexOnlineToken
- 音楽ライブラリ管理

## Files
- `/alpha/media/music/Rockin Jukebox`
- `/alpha/media/archive/Rockin Jukebox (untagged backup 2026-12-22)`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 4 · Confidence: 1_
