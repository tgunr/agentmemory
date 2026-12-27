---
type: CommandRun
title: Inspected macOS Music library preference plists via SSH
description: Compared current and previous Music Library preferences on mini.local
resource: agentmemory://observation/obs_my1ip7q1_eac6ccb600fe
tags: ["plutil -p", "macOS Music library preferences", "EAS subscription metadata", "SSH remote inspection", "music library migration", "commandrun"]
timestamp: 2026-12-24T12:08:05.209247+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

An SSH command read the Music app preferences for the current Music Library and a previous library snapshot to compare subscription and update metadata. The comparison shows the same EAS subscription key structure and renewal window but different renewal timestamps and metadata keys, which is useful for assessing library migration or sync state.

## Facts
- Ran plutil -p over the current and prior Music Library preference files on mini.local through an SSH terminal command; command exited successfully.
- Current preferences include ea-enabled-key = 1 and an ea-subscription-key entry keyed by skd://itunes.apple.com/P000000000/s1/e1 with key-data length 3342; key-data contents were not copied into this record.
- Current subscription metadata has renew-after = 86400 and renewal-time = 1798190808352; current preferences also contain last-artist-artwork-date = 2026-12-24 09:26:56 +0000 and last-census-update = -414018090.
- Previous library preferences have ea-enabled-key = 1 and the same subscription key identifier, key-data length 3342, and renew-after = 86400; their renewal-time = 1783701620918, last-artist-artwork-date = 2026-07-09 16:40:26 +0000, and last-sub-update = -434192781.
- The current preferences list last-census-update whereas the previous preferences list last-sub-update, indicating metadata key differences between library versions.

## Concepts
- plutil -p
- macOS Music library preferences
- EAS subscription metadata
- SSH remote inspection
- music library migration

## Files
- `~/Music/Music/Music Library.musiclibrary/Preferences.plist`
- `~/Music/Music/Previous Libraries.localized/Music Library [2026-07-13 10.21.55].musiclibrary/Preferences.plist`

_Importance: 4 · Confidence: 1_
