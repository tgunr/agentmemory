---
type: discovery
title: plex-music-library skill viewed
description: skill_view returned the plex-music-library skill definition
resource: agentmemory://observation/obs_mxz3lz7d_8f788d56dac9
tags: ["Plex music library", "ID3 tagging", "plex-music-library", "メディアライブラリ", "discovery"]
timestamp: 2026-12-22T19:30:07.609506+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

The agent viewed the plex-music-library skill definition via skill_view. The skill provides procedures for fixing Plex music library metadata issues by tagging MP3s with ID3, organizing folder structure to match Plex's album model, and verifying via the Plex API on the pve server.

## Facts
- Skill name: plex-music-library, category: media, version: 1.0.0, author: Hermes Agent, license: MIT
- Description: Tag MP3s and fix Plex music artist/album/cover art; tags: plex, music, mp3, id3, mutagen, tagging, cover-art, media
- Related skills: media-tools, spotify; platforms: linux, macos; prerequisites: terminal, read_file, write_file
- Plex Media Server runs on pve (Linux); music section key 6, root /alpha/media/music; API at http://127.0.0.1:32400
- Data dir: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/; Preferences.xml contains PlexOnlineToken
- Skill covers ID3 tagging, folder layout (Artist/Album/NN - Title.mp3), forcing Plex rescan, and API verification

## Concepts
- Plex music library
- ID3 tagging
- plex-music-library
- メディアライブラリ

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/alpha/media/music`

_Importance: 4 · Confidence: 1_
