---
type: discovery
title: Apple Music organize/copy prefs not in checked locations
description: Investigated com.apple.Music defaults, musicdb binary, and Preferences.plist
resource: agentmemory://observation/obs_my43mfn3_548eaa4b290b
tags: ["Apple Music preferences", "macOS defaults domains", "Music Library.musiclibrary", "discovery"]
timestamp: 2026-12-26T07:29:19.791316+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

Searched three candidate stores for Apple Music's "organize library / copy files to Media folder" preference. None of com.apple.Music user defaults, the musicdb binary, or Preferences.plist contain those keys. The relevant setting must live elsewhere (likely in a different plist/domain or inside the library package).

## Facts
- `defaults read com.apple.Music` returned no matches for organize/copyFiles/keep/MediaFolder
- `strings` on `Library Preferences.musicdb` returned no matches for organize/copy/media/lossless/download
- `Preferences.plist` only contains EA (FairPlay/DRM) subscription keys, last-artist-artwork-date, and last-census-update
- Apple Music library organize/copy-files settings are not stored in these three locations

## Concepts
- Apple Music preferences
- macOS defaults domains
- Music Library.musiclibrary

## Files
- `~/Music/Music/Music Library.musiclibrary/Library Preferences.musicdb`
- `~/Music/Music/Music Library.musiclibrary/Preferences.plist`

_Importance: 4 · Confidence: 1_
