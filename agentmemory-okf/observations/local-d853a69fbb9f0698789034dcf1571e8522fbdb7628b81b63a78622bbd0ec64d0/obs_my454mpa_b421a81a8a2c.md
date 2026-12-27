---
type: CommandRun
title: Read Music.app localized strings for smart playlist/download settings
description: Extracted iCloud/location criteria and audio quality labels from en.lproj resources
resource: agentmemory://observation/obs_my454mpa_b421a81a8a2c
tags: ["macOS Music app", "localized strings", "smart playlist criteria", "audio quality", "iCloud music library", "commandrun"]
timestamp: 2026-12-26T08:11:28.366176+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

The command inspected Music.app's English localized string resources to find smart playlist criteria and download/audio quality labels. It confirmed available cloud status and location criteria plus several download quality strings, with the full Localizable output truncated.

## Facts
- Command read /System/Applications/Music.app/Contents/Resources/en.lproj/SmartPlaylistEditor.strings and Localizable.strings.
- SmartPlaylistEditor strings define cloud status criteria for Apple Music, Duplicate, Error, Ineligible, Matched, No Longer Available, Not Uploaded, Purchased, Removed, and Uploaded.
- Location criteria distinguish tracks as iCloud versus on this computer.
- Localizable strings include download audio quality labels: High Quality (128 kbps), High Quality (%S kbps), High Resolution Lossless Audio, and High Quality (Up To 4K).
- Output also contains a Dolby Atmos downloaded-version playback note and a "Protected App..." entry before truncation.
- Command completed successfully in 358 ms with no error.

## Concepts
- macOS Music app
- localized strings
- smart playlist criteria
- audio quality
- iCloud music library

## Files
- `/System/Applications/Music.app/Contents/Resources/en.lproj/SmartPlaylistEditor.strings`
- `/System/Applications/Music.app/Contents/Resources/en.lproj/Localizable.strings`

_Importance: 3 · Confidence: 1_
