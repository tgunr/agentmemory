---
type: file_write
title: Created plex-music-library skill guide
description: post_tool_call hook, create operation, category media
resource: agentmemory://observation/obs_mxyykiay_17b78118afb8
tags: ["Plex music library", "ID3 tagging", "mutagen", "Plex API", "media library management", "file_write"]
timestamp: 2026-12-22T17:09:00.970519+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A comprehensive Plex Music Library skill was created covering diagnosis and repair of wrong artist/album/title/cover art in Plex. It addresses missing ID3 tags, folder-layout mismatches, Plex rescanning, API verification, and YouTube Music cover-art extraction. The guide documents the local Plex server layout on pve and includes SQL for inspecting the library database.

## Facts
- Skill name: plex-music-library, version 1.0.0, author Hermes Agent, license MIT
- Plex Media Server runs on host pve (Linux), systemd unit plexmediaserver
- Plex data dir: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/
- Music section key 6, root /alpha/media/music (Mac path /Volumes/alpha/media/music)
- Plex API at http://127.0.0.1:32400, token extracted from Preferences.xml PlexOnlineToken
- respectTags (Prefer local metadata) is true on section 6
- Procedure covers inspecting via ffprobe and sqlite3 on com.plexapp.plugins.library.db
- Cover art sourced from YouTube maxresdefault.jpg with PIL-based square-panel crop detection
- Folder layout models: one album many songs (Artist/Album/NN - Title.mp3) or one album per song (singles)
- Tool call ID: call_5186f14149961c9e3f4e2032, task ID local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
- Duration 917ms, status ok, no error

## Concepts
- Plex music library
- ID3 tagging
- mutagen
- Plex API
- media library management

## Files
- `skills/plex-music-library.md`

_Importance: 5 · Confidence: 1_
