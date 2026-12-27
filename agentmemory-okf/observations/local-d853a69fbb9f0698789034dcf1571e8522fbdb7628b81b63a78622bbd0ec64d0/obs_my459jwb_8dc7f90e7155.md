---
type: discovery
title: Extracted smart playlist criteria tokens from macOS Music.app
description: Enumerated available SmartPlaylistEditor filter placeholders and cloud/location values
resource: agentmemory://observation/obs_my459jwb_8dc7f90e7155
tags: ["smart playlist", "iCloud Music Library", "macOS Music.app", "localized strings extraction", "discovery"]
timestamp: 2026-12-26T08:15:18.011123+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

Ran plutil on Music.app's SmartPlaylistEditor.strings to enumerate all smart playlist filter criteria available in the macOS Music app. Discovered the full set of criteria tokens and their possible enum values (notably cloud status and location/iCloud), useful for understanding or replicating smart playlist rule construction.

## Facts
- Source file: /System/Applications/Music.app/Contents/Resources/en.lproj/SmartPlaylistEditor.strings
- Extracted ~80 unique criteria tokens including album, artist, bitrate, bpm, date_added, genre, icloudstatus, kind, local, playdate, rating, track_number, trackkinds, userplaycount, etc.
- Cloud status (icloudstatus) possible values: Apple Music, Duplicate, Error, Ineligible, Matched, No Longer Available, Not Uploaded, Purchased, Removed, Uploaded
- Location (trackkinds) includes "iCloud" as a filterable value
- Token format is %[name]@, with localized display strings mapped via plutil

## Concepts
- smart playlist
- iCloud Music Library
- macOS Music.app
- localized strings extraction

## Files
- `/System/Applications/Music.app/Contents/Resources/en.lproj/SmartPlaylistEditor.strings`

_Importance: 4 · Confidence: 1_
