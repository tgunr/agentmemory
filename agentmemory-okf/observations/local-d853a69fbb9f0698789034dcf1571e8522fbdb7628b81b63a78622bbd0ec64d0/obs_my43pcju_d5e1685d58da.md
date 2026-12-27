---
type: discovery
title: Inspected iTunes/Music library export XML tracks
description: Parsed /tmp/hermes-music/library_export.xml via plistlib
resource: agentmemory://observation/obs_my43pcju_d5e1685d58da
tags: ["iTunes library export", "plist parsing", "Apple Music DRM (m4p)", "iTunes Match", "discovery"]
timestamp: 2026-12-26T07:31:35.754670+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

Parsed the plist library export and enumerated file tracks, revealing a mixed library: locally owned m4a/mp3 files on /Volumes/alpha plus DRM-protected Apple Music m4p downloads under /Users/davec/Music. Matched/Purchased flags distinguish iTunes Match and purchased content from streaming rentals. Full enumeration is truncated, so remaining tracks are not yet captured.

## Facts
- Export file is /tmp/hermes-music/library_export.xml, an Apple Music/iTunes plist library export
- Tracks are type 'File' with Name, Artist, Album, Matched, Purchased, and Location fields
- Local-owned files live under /Volumes/alpha/media/itunes/... (m4a/mp3), e.g. Tori Amos "Lust", A-HA "Take On Me" (Matched), Everlast "Saving Grace (Theme)" (Purchased)
- Apple Music DRM-protected tracks (m4p) live under /Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox/... with Matched/Purchased both None
- Orson Wells "The War Of The Worlds" is an mp3 under /Volumes/alpha/music/Music/Media.localized/.../Unknown Album/
- Output was truncated; the second query for tracks with Kind None produced no visible lines before truncation

## Concepts
- iTunes library export
- plist parsing
- Apple Music DRM (m4p)
- iTunes Match

## Files
- `/tmp/hermes-music/library_export.xml`

_Importance: 4 · Confidence: 1_
