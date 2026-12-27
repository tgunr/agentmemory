---
type: CommandRun
title: SSH query of Apple Music preferences on mini.local
description: Ran plutil against com.apple.Music.plist to inspect library/media paths
resource: agentmemory://observation/obs_my1h3qix_6dc60448ea90
tags: ["Apple Music plist", "com.apple.Music.plist", "plutil", "macOS preferences", "media library path", "commandrun"]
timestamp: 2026-12-24T11:23:23.529978+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

Queried the Apple Music preferences plist on a remote Mac (mini.local) to locate the Music Library and Media folder paths. The output confirms the library is stored under /Users/davec/Music/Music/Music Library.musiclibrary and media under /Users/davec/Music/Music/Media.localized, along with 7010 total preference keys.

## Facts
- Executed via SSH: ssh mini.local 'plutil -p ~/Library/Preferences/com.apple.Music.plist | grep -i -E "folder|path|media|library|location|download|volume|smb|/Volumes|Users" | head -60'
- Library URL: file:///Users/davec/Music/Music/Music%20Library.musiclibrary/
- Media folder URL: file:///Users/davec/Music/Music/Media.localized/
- Total plist keys: 7010
- Command completed successfully, exit_code 0, duration 875ms

## Concepts
- Apple Music plist
- com.apple.Music.plist
- plutil
- macOS preferences
- media library path

## Files
- `~/Library/Preferences/com.apple.Music.plist`

_Importance: 5 · Confidence: 1_
