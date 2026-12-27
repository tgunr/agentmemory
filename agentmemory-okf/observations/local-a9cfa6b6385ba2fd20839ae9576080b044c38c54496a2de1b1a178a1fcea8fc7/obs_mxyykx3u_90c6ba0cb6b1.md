---
type: discovery
title: Viewed plex-music-library skill definition
description: skill_view returned full skill metadata and content for MP3 tagging/Plex library repair
resource: agentmemory://observation/obs_mxyykx3u_90c6ba0cb6b1
tags: ["Plex Music Library", "MP3 ID3 tagging", "mutagen", "Plex Media Server API", "media library organization", "plex-music-library", "discovery"]
timestamp: 2026-12-22T17:09:20.154648+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the full plex-music-library skill, which documents how to fix Plex music metadata (wrong artist/album/title/cover art) by embedding ID3 tags, organizing folders per Plex's model, and triggering library rescans. The skill references a local Plex server on pve with music section 6 and provides sqlite3 queries and mutagen-based tagging steps.

## Facts
- Skill name: plex-music-library, category: media, version: 1.0.0, author: Hermes Agent, license: MIT
- Tags: plex, music, mp3, id3, mutagen, tagging, cover-art, media
- Related skills: media-tools, spotify
- Plex Media Server runs on host pve, systemd unit plexmediaserver, data dir /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/
- Music section key 6, root /alpha/media/music (Mac path /Volumes/alpha/media/music), API http://127.0.0.1:32400
- Procedure covers inspecting Plex SQLite DB, tagging with mutagen/ffprobe, fixing folder layout (Artist/Album/NN - Title.mp3), forcing Plex rescan, verifying via Plex API

## Concepts
- Plex Music Library
- MP3 ID3 tagging
- mutagen
- Plex Media Server API
- media library organization
- plex-music-library

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/alpha/media/music`

_Importance: 4 · Confidence: 1_
