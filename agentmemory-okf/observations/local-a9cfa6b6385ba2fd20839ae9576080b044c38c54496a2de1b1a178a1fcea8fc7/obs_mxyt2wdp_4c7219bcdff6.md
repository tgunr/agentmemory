---
type: CommandRun
title: Explored Apple Music library directory structure
description: Terminal command listing ~/Music/Music and checking for artwork cache and iTunes media
resource: agentmemory://observation/obs_mxyt2wdp_4c7219bcdff6
tags: ["Apple Music library", "musiclibrary", "artwork cache", "macOS Music app", "commandrun"]
timestamp: 2026-12-22T14:35:21.325291+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A terminal command explored the user's Apple Music directory to locate music libraries, artwork caches, and iTunes media. It discovered the active Music Library.musiclibrary and dated backups under Previous Libraries, but found no artwork cache images and confirmed /alpha/media/itunes is missing.

## Facts
- Command ran: ls ~/Music/Music; find ~/Music/Music -maxdepth 3 -type d; find artwork/jpg/png; ls -la /alpha/media/itunes
- Found active Music Library.musiclibrary at /Users/davec/Music/Music/Music Library.musiclibrary
- Found Previous Libraries with backups dated 2025-06-29 and 2026-07-13
- Media.localized contains Music subfolders including Everlast and Rockin' Jukebox
- No artwork cache files (*artwork*, *.jpg, *.png) were found
- /alpha/media/itunes directory does not exist

## Concepts
- Apple Music library
- musiclibrary
- artwork cache
- macOS Music app

## Files
- `/Users/davec/Music/Music`
- `/alpha/media/itunes`

_Importance: 3 · Confidence: 1_
