---
type: CommandRun
title: Inspect A-HA music folder contents under /alpha/media/music
description: Listed Hunting High And Low and all A-HA subdirectories; found album artwork but no audio in Hunting High And Low
resource: agentmemory://observation/obs_my1in7jq_e0628562b53d
tags: ["music library inspection", ".m4p audio files", "album artwork metadata", "Plex media library", "directory listing / filesystem exploration", "commandrun"]
timestamp: 2026-12-24T12:06:31.670238+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 2
confidence: 1
---
# Summary

A terminal listing of the A-HA music library was run to check folder contents. Key finding: the Hunting High And Low album folder has no audio tracks, only album art, metadata files, and a stray .hermes_wtest file, while other folders like Stay On These Roads hold .m4p tracks. This may matter for media library cleanup or duplicate/empty folder detection.

## Facts
- /alpha/media/music/A-HA contains subfolders: The Singles 1984-2004 (Remastered), 25 (Deluxe Version), Stay On These Roads, Scoundrel Days, Memorial Beach, Hunting High And Low, Cast In Steel
- Hunting High And Low contains only artwork/metadata files: AlbumArt_{0D844886-7401-4301-8CCA-421585C6B54D}_Large.jpg, _Small.jpg, AlbumArtSmall.jpg, Folder.jpg, Thumbs.db, desktop.ini, .DS_Store, and .hermes_wtest — no audio files
- .hermes_wtest is a 5-byte file owned by davec, dated Dec 24 05:55, present in Hunting High And Low (and referenced in the A-HA root listing)
- Stay On These Roads contains 10 .m4p tracks: 01 Stay On These Roads.m4p through 10 You'll End Up Crying.m4p
- Most music library files are owned by user plex; other files dated Aug 20 2019, some dirs Jun 19 2022

## Concepts
- music library inspection
- .m4p audio files
- album artwork metadata
- Plex media library
- directory listing / filesystem exploration

## Files
- `/alpha/media/music/A-HA/Hunting High And Low/`
- `/alpha/media/music/A-HA/Stay On These Roads/`
- `/alpha/media/music/A-HA/Hunting High And Low/.hermes_wtest`

_Importance: 2 · Confidence: 1_
