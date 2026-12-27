---
type: CommandRun
title: Explored Apple Music library structure and preferences
description: Listed Media.localized/Apple Music directory and read Music Library plist on user device
resource: agentmemory://observation/obs_my41nx7j_a42516bd68ee
tags: ["Apple Music library", ".m4p audio files", "Media.localized", "plist preferences", "commandrun"]
timestamp: 2026-12-26T06:34:29.983429+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

A terminal command enumerated the Apple Music media folder under ~/Music/Music/Media.localized/Apple Music/Rockin' Jukebox/, revealing organized single-track directories containing protected .m4p audio files. It also attempted to read the Music Library.musiclibrary/Preferences.plist, which confirmed Apple Music subscription (EA) keys are enabled and included renewal metadata. This matters for understanding the local music library layout and subscription state.

## Facts
- Command ran on device "user" with exit code 0, duration 157 ms, no error
- Directory ~/Music/Music/Media.localized/Apple Music/Rockin' Jukebox/ contains single-track folders with .m4p files
- Sample file: "01 A life of love.m4p" (8,330,275 bytes) under "A life of love - Single"
- Preferences.plist shows ea-enabled-key = 1 and ea-subscription-key with renewal data
- Plist last-artist-artwork-date = "2026-12-26 06:26:38 +0000"

## Concepts
- Apple Music library
- .m4p audio files
- Media.localized
- plist preferences

## Files
- `~/Music/Music/Media.localized/Apple Music/Rockin' Jukebox/`
- `~/Music/Music/Music Library.musiclibrary/Preferences.plist`

_Importance: 4 · Confidence: 1_
