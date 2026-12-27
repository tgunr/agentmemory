---
type: CommandRun
title: grep search locates media-folder-url and Volumes/alpha in Music/TV plist files
description: Terminal command run on user device davec
resource: agentmemory://observation/obs_my23irrp_38578e1e5ec3
tags: ["macOS property list files", "Apple Music preferences", "grep file search", "commandrun"]
timestamp: 2026-12-24T21:50:56.533317+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched macOS Apple Music and TV preference directories for two strings. It found "media-folder-url" in com.apple.TV.plist and com.apple.Music.plist, and "Volumes/alpha" in com.apple.Music.plist, identifying where music library media folder configuration is stored.

## Facts
- Command searched for "media-folder-url" in ~/Library/Preferences, ~/Library/Group Containers/group.com.apple.music, ~/Library/Containers/com.apple.Music.MusicStorageExtension, ~/Library/Application Support/Music, and ~/Music/Music
- Command then searched for "Volumes/alpha" in a subset of those Apple Music directories
- media-folder-url found in /Users/davec/Library/Preferences/com.apple.TV.plist and /Users/davec/Library/Preferences/com.apple.Music.plist
- Volumes/alpha found in /Users/davec/Library/Preferences/com.apple.Music.plist
- Exit code 0, no error, duration 28501 ms

## Concepts
- macOS property list files
- Apple Music preferences
- grep file search

## Files
- `/Users/davec/Library/Preferences/com.apple.TV.plist`
- `/Users/davec/Library/Preferences/com.apple.Music.plist`

_Importance: 5 · Confidence: 1_
