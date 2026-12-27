---
type: CommandRun
title: Discovered Apple Music media folder via plist inspection
description: macOS defaults and plutil used to locate Music Library media path
resource: agentmemory://observation/obs_my21lviw_b26a434f007d
tags: ["macOS defaults plist", "Apple Music media folder", "alias bookmark data", "plutil", "commandrun"]
timestamp: 2026-12-24T20:57:22.136829+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

A Python script exported com.apple.Music defaults and parsed plist files to locate the Music app media folder. It confirmed the media folder URL and bookmark data point to /Users/davec/Music/Music/Media.localized/. Additional plist files were inspected for library preferences and subscription metadata.

## Facts
- media-folder-url is file:///Users/davec/Music/Music/Media.localized/
- media-folder-bookmark is a binary alias/bookmark resolving to /Users/davec/Music/Music/Media.localized/
- com.apple.Music.plist exists at /Users/davec/Library/Preferences/com.apple.Music.plist (52311 bytes)
- .Media Preferences.plist exists at ~/Music/Music/Media.localized/ (309 bytes, GUID C80BB8C6-79EE-ACE6-359D-56B3EEC2F9F7)
- Music Library.musiclibrary/Preferences.plist contains Apple Music subscription/EA keys and last-artist-artwork-date 2026-12-24
- Command was auto-approved via saved 'always' approval for heredoc script execution

## Concepts
- macOS defaults plist
- Apple Music media folder
- alias bookmark data
- plutil

## Files
- `/Users/davec/Library/Preferences/com.apple.Music.plist`
- `/Users/davec/Music/Music/Media.localized/.Media Preferences.plist`
- `/Users/davec/Music/Music/Music Library.musiclibrary/Preferences.plist`

_Importance: 5 · Confidence: 1_
