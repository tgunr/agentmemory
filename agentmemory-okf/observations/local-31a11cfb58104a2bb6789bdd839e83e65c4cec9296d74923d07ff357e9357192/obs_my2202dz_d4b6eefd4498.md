---
type: CommandRun
title: Inspected Apple Music media folder config and playback logs
description: Terminal command on user device checking com.apple.Music.plist and Music process logs
resource: agentmemory://observation/obs_my2202dz_d4b6eefd4498
tags: ["Apple Music preferences", "media folder configuration", "plist", "macOS log show", "MediaPlaybackCore", "commandrun"]
timestamp: 2026-12-24T21:08:24.215616+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 3
confidence: 1
---
# Summary

A terminal command inspected Apple Music preferences and system logs to identify the configured media folder location and recent playback activity. The plist reveals the media folder is set to /Users/davec/Music/Music/Media.localized/ with a bookmark alias, and logs confirm Music was actively playing a track during the queried window despite minor SQL process assertion errors.

## Facts
- Command checked ~/Library/Preferences/com.apple.Music.plist for media-folder keys and recent Music process logs
- media-folder-url is file:///Users/davec/Music/Music/Media.localized/
- media-folder-bookmark exists with length 956 bytes
- Plist file is 52311 bytes, owned by davec:staff, modified Dec 24 14:16
- Logs show Music app playing "Speed to the Sound of Loneliness" around 05:20:01-05:20:02 on 2026-12-24
- Command duration 2248ms, status ok, no error

## Concepts
- Apple Music preferences
- media folder configuration
- plist
- macOS log show
- MediaPlaybackCore

## Files
- `/Users/davec/Library/Preferences/com.apple.Music.plist`

_Importance: 3 · Confidence: 1_
