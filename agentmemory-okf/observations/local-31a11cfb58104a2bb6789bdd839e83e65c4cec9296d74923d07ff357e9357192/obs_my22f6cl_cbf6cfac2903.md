---
type: CommandRun
title: Inspected Apple Music library preferences and playback history
description: macOS terminal command on user device
resource: agentmemory://observation/obs_my22f6cl_cbf6cfac2903
tags: ["Apple Music plist preferences", "Music Library.musiclibrary Preferences History.dat Queue.dat", "Apple Music cloudUniversalLibraryID storeAdamID", "Apple Music ライブラリ設定", "commandrun"]
timestamp: 2026-12-24T21:20:09.189004+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect Apple Music configuration by parsing com.apple.Music.plist and examining the Music Library.musiclibrary Preferences directory. The output confirmed the library path, media folder location, and revealed playback history and queue data including recently played and queued tracks with their Apple Music identifiers.

## Facts
- Apple Music library located at /Users/davec/Music/Music/Music Library.musiclibrary/
- Media folder URL is file:///Users/davec/Music/Music/Media.localized/
- Preferences directory contains History.dat (4,093,312 bytes) and Queue.dat (627,166 bytes)
- History.dat shows recently played track "Prom Heartbreak" with cloudUniversalLibraryID i.80MLNFEGqXr and storeAdamID 6796744715
- Queue.dat shows queued track "Up, Up and Away (Remastered)" by The 5th Dimension with adamID 425014980
- Command completed successfully with exit code 0 and no error

## Concepts
- Apple Music plist preferences
- Music Library.musiclibrary Preferences History.dat Queue.dat
- Apple Music cloudUniversalLibraryID storeAdamID
- Apple Music ライブラリ設定

## Files
- `/Users/davec/Music/Music/Music Library.musiclibrary/Preferences/History.dat`
- `/Users/davec/Music/Music/Music Library.musiclibrary/Preferences/Queue.dat`
- `~/Library/Preferences/com.apple.Music.plist`

_Importance: 4 · Confidence: 1_
