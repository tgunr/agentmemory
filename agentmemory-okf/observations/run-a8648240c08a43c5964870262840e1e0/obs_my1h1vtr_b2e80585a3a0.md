---
type: CommandRun
title: SSH inspection of Apple Music library and EA subscription keys
description: mini.local Music directory and Preferences.plist
resource: agentmemory://observation/obs_my1h1vtr_b2e80585a3a0
tags: ["Apple Music library", "EA subscription key", "plist", "SSH", "commandrun"]
timestamp: 2026-12-24T11:21:57.087679+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

An SSH command to mini.local listed the Apple Music Media.localized directories and dumped Preferences.plist, revealing an active EA (Apple Music) subscription entitlement with renewal metadata. The Library Preferences.musicdb file was also targeted but produced no visible output. The command completed successfully with exit code 0.

## Facts
- SSH target: mini.local, user davec, path /Users/davec/Music/Music/
- Directories Media.localized and Media.localized/Music exist (drwxr-xr-x)
- Preferences.plist contains EA subscription key skd://itunes.apple.com/P000000000/s1/e1 with key-data length 3342 bytes
- EA subscription renew-after: 86400 seconds, renewal-time: 1798190808352
- last-artist-artwork-date: 2026-12-24 09:26:56 +0000; last-census-update: -414018090
- Library Preferences.musicdb read attempted; command exit_code 0, duration 3300 ms

## Concepts
- Apple Music library
- EA subscription key
- plist
- SSH

## Files
- `/Users/davec/Music/Music/Media.localized`
- `/Users/davec/Music/Music/Media.localized/Music`
- `/Users/davec/Music/Music/Music Library.musiclibrary/Preferences.plist`
- `/Users/davec/Music/Music/Music Library.musiclibrary/Library Preferences.musicdb`

_Importance: 5 · Confidence: 1_
