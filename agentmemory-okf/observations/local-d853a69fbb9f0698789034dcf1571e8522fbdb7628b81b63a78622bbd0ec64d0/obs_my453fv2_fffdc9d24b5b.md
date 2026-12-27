---
type: CommandRun
title: Extract SmartPlaylistEditor.strings from macOS Music.app
description: plutil -p on Music.app smart playlist editor localized strings
resource: agentmemory://observation/obs_my453fv2_fffdc9d24b5b
tags: ["macOS Music app", "smart playlist", "localized strings", "plutil", "commandrun"]
timestamp: 2026-12-26T08:10:32.846467+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

Ran plutil to dump the Music.app smart playlist editor localized strings resource, filtered to quoted entries. The output reveals the full set of smart playlist rule fields, operators, and display labels used by macOS Music, including album/artist metadata, ratings, love/favorite states, and media properties like HDR/4K. Useful as a reference for smart playlist field/operator vocabulary.

## Facts
- Command ran successfully (status ok, 184ms, no error)
- File inspected: /System/Applications/Music.app/Contents/Resources/en.lproj/SmartPlaylistEditor.strings
- Output contains smart playlist rule key-to-label mappings (e.g., album_artist -> Album Artist, album -> Album, albumrating -> Album Rating)
- Includes operators: begins with, contains, does not contain, ends with, is, is not, is greater than, is less than, is in the range
- Includes boolean fields: Has HDR, Is 4K, Album Love/Liked state, Album Favorite/Suggest Less
- Output truncated at ~120 lines

## Concepts
- macOS Music app
- smart playlist
- localized strings
- plutil

## Files
- `/System/Applications/Music.app/Contents/Resources/en.lproj/SmartPlaylistEditor.strings`

_Importance: 3 · Confidence: 1_
