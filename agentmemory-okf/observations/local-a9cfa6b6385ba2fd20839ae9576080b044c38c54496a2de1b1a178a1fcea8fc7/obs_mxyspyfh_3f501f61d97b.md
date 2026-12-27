---
type: CommandRun
title: Listed Rockin' Jukebox Apple Music directory
description: Terminal ls/find on user's Apple Music Media.localized folder
resource: agentmemory://observation/obs_mxyspyfh_3f501f61d97b
tags: ["Apple Music library", ".m4p audio format", "terminal file listing", "commandrun"]
timestamp: 2026-12-22T14:25:17.453753+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 2
confidence: 1
---
# Summary

A terminal listing of the Rockin' Jukebox directory in the user's Apple Music library revealed it contains multiple single-track .m4p audio files organized in "Song Title - Single" folders, consistent with an Apple Music-purchased or matched collection. The command succeeded, showing both directory metadata and the first 100 audio file paths.

## Facts
- Command: ls -la and find -type f | head -100 on "/Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox"
- Directory contains subfolders named like "Song Title - Single" (e.g., "Maria - Single", "Heartbraker - Single")
- Audio files are .m4p format (Apple FairPlay DRM-protected AAC), e.g., "01 Maria.m4p"
- 19 single directories visible; files organized as artist/album/track hierarchy
- Command completed successfully in 109ms with no errors; task_id local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7

## Concepts
- Apple Music library
- .m4p audio format
- terminal file listing

## Files
- `/Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox`

_Importance: 2 · Confidence: 1_
