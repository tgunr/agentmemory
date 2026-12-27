---
type: CommandRun
title: Inspected Apple Music library and searched for jukebox files
description: Terminal command listing Music Library contents and running mdfind searches
resource: agentmemory://observation/obs_mxyt4sme_817020df8780
tags: ["Apple Music library", "mdfind spotlight search", "jukebox", "Music Library.musiclibrary", "commandrun"]
timestamp: 2026-12-22T14:36:49.766457+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command listed the contents of the user's Apple Music Library and searched the filesystem for jukebox-related files. The search located a Rockin' Jukebox directory in Apple Music media and libspotify jukebox example projects in iCloud-synced sources, suggesting investigation into music library metadata or jukebox artwork assets.

## Facts
- Command ran with exit_code 0, status ok, duration 488ms
- Music Library at /Users/davec/Music/Music/Music Library.musiclibrary contains Library.musicdb, Genius.itdb, Extras.itdb, Application.musicdb, Preferences.plist, and com.apple.MusicKit subdirectory
- mdfind "Rockin Jukebox" found /Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox
- mdfind -name "jukebox" found cocoalibspotify jukebox example paths under /Users/davec/Library/Mobile Documents/com~apple~CloudDocs/Sources/Projects/cocoalibspotify

## Concepts
- Apple Music library
- mdfind spotlight search
- jukebox
- Music Library.musiclibrary

## Files
- `/Users/davec/Music/Music/Music Library.musiclibrary`
- `/Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox`
- `/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/Sources/Projects/cocoalibspotify/Mac Framework/libspotify-9.1.32-Darwin-universal/doc/examples/jukebox`

_Importance: 4 · Confidence: 1_
