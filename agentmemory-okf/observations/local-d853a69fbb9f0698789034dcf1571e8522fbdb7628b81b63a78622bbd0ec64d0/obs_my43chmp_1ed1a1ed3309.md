---
type: discovery
title: Apple Music prefs inspected for lossless/quality settings
description: macOS plutil grep of Music app preferences
resource: agentmemory://observation/obs_my43chmp_1ed1a1ed3309
tags: ["Apple Music preferences", "plutil plist inspection", "AAC Encoder", "lossless audio settings", "discovery"]
timestamp: 2026-12-26T07:21:35.809157+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

Ran plutil against Apple Music's global and per-library preference plists to find lossless/quality/download settings. The global prefs only exposed AAC Encoder, artwork auto-download, and a download concurrency of 3; no explicit lossless or bitrate keys appeared, and the per-library prefs had no matching keys. This suggests lossless/quality options may be stored elsewhere or under different key names.

## Facts
- encoderName set to "AAC Encoder" in ~/Library/Preferences/com.apple.Music.plist
- automaticallyDownloadArtwork is true
- userMaxConcurrentDownloads is 3
- No lossless/quality/download bitrate keys surfaced in the global Music prefs grep
- Per-library Preferences.plist (~/Music/Music/Music Library.musiclibrary/Preferences.plist) returned no matches for lossless/quality/download/media

## Concepts
- Apple Music preferences
- plutil plist inspection
- AAC Encoder
- lossless audio settings

## Files
- `~/Library/Preferences/com.apple.Music.plist`
- `~/Music/Music/Music Library.musiclibrary/Preferences.plist`

_Importance: 3 · Confidence: 1_
