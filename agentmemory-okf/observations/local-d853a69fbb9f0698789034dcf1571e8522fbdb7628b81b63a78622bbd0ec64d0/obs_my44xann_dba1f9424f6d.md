---
type: CommandRun
title: Inspect Apple Music preferences for lossless/quality settings
description: Checked com.apple.Music plist and defaults; found AAC encoder settings but no explicit lossless quality keys
resource: agentmemory://observation/obs_my44xann_dba1f9424f6d
tags: ["Apple Music preferences", "macOS plist", "AAC Encoder", "audio quality settings", "commandrun"]
timestamp: 2026-12-26T08:05:46.163954+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

Ran stat, plutil, and defaults commands against Apple Music preference files to identify audio quality or lossless settings. The inspection found AAC encoder and artwork/download concurrency settings, but did not expose explicit lossless or quality configuration keys.

## Facts
- com.apple.Music.plist was modified 2026-12-26 01:32:40.
- Music library files include Application.musicdb, Library.musicdb, Extras.itdb, Genius.itdb, and Preferences.plist.
- Preferences include encoderName set to "AAC Encoder".
- Preferences include automaticallyDownloadArtwork set to true and userMaxConcurrentDownloads set to 3.
- No keys matching lossless, quality, download, AAC bitrate, or similar quality settings were found in the checked plist/defaults output.

## Concepts
- Apple Music preferences
- macOS plist
- AAC Encoder
- audio quality settings

## Files
- `~/Library/Preferences/com.apple.Music.plist`
- `~/Music/Music/Music Library.musiclibrary/Preferences.plist`

_Importance: 4 · Confidence: 1_
