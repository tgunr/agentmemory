---
type: CommandRun
title: Queried Apple Music plist via SSH on mini.local
description: Remote plutil inspection of com.apple.Music.plist
resource: agentmemory://observation/obs_my1j1hbv_c5b4f0223842
tags: ["macOS plist", "Apple Music library path", "SSH remote execution", "plutil", "commandrun"]
timestamp: 2026-12-24T12:17:37.531409+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A remote SSH command was run on mini.local to inspect Apple Music preferences using plutil. The output revealed the Music library location at /Users/davec/Music/Music/Music Library.musiclibrary/ and the media folder at /Users/davec/Music/Music/Media.localized/, with cloud music library support enabled.

## Facts
- Executed: ssh mini.local 'plutil -p ~/Library/Preferences/com.apple.Music.plist | grep -i -E "media|folder|library|volume|path|location" | head -60'
- Exit code 0, status ok, duration 625ms
- library-url: file:///Users/davec/Music/Music/Music%20Library.musiclibrary/
- media-folder-url: file:///Users/davec/Music/Music/Media.localized/
- doesStoreSupportCloudMusicLibrary: 1
- Remote user account: davec; host: mini.local

## Concepts
- macOS plist
- Apple Music library path
- SSH remote execution
- plutil

## Files
- `~/Library/Preferences/com.apple.Music.plist`

_Importance: 4 · Confidence: 1_
