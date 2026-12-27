---
type: Search
title: Web search for iTunes Match song download instructions
description: Downloading Matched and Purchased songs from Music app without duplicates
resource: agentmemory://observation/obs_my41nmfq_6b25de0843dd
tags: ["iTunes Match", "Music app Smart Playlist", "movpkg format", "iCloud music library", "search"]
timestamp: 2026-12-26T06:34:16.022645+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

A web_search returned guidance on downloading iTunes Match and Purchased songs via a Smart Playlist filtered by Cloud Status. Results also warn that Purchased songs may arrive as unplayable movpkg files in a separate Apple Music folder, potentially splitting libraries and complicating backups.

## Facts
- Tool: web_search with query about downloading all Matched and Purchased songs without duplicates to media folder
- AppleToolBox method: create Smart Playlist with Bit Rate less than 256kbps, Media Kind Music, Cloud Status Matched or Purchased; then CMD+A and Download
- Downloaded files go to the Music folder under the logged-in user on Mac
- Some Purchased songs download as movpkg format into Music/Music/Media/Apple Music instead of Music/Music/Media/Music
- movpkg files cannot be played outside Music.app and can split albums between folders
- Turning off lossless downloads may avoid movpkg format delivery

## Concepts
- iTunes Match
- Music app Smart Playlist
- movpkg format
- iCloud music library

## Files
- `https://appletoolbox.com/download-itunes-match-songs/`
- `https://discussions.apple.com/thread/253851054`

_Importance: 3 · Confidence: 1_
