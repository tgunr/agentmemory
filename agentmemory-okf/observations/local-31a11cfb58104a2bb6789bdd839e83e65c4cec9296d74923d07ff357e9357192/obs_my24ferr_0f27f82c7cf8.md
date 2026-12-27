---
type: CommandRun
title: Inspected Apple Music plist config and Music process status
description: User device diagnostic of Music library paths and CPU usage
resource: agentmemory://observation/obs_my24ferr_0f27f82c7cf8
tags: ["Apple Music plist", "macOS plutil defaults", "osascript AppleScript", "process monitoring", "high CPU usage", "commandrun"]
timestamp: 2026-12-24T22:16:19.335045+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Apple Music preferences plist to locate the library and media folder URLs, verified the Music app is responsive via AppleScript, and reported the Music process (PID 34799) consuming 99% CPU for over 12 hours elapsed, indicating sustained high resource usage.

## Facts
- Plist path: /Users/davec/Library/Preferences/com.apple.Music.plist, modified Dec 24 16:03:00 2026
- library-url => file:///Users/davec/Music/Music/Music%20Library.musiclibrary/
- media-folder-url => file:///Users/davec/Music/Music/Media.localized/
- osascript confirmed Music app responds with name "Music"
- Music process PID 34799: 99.0% CPU, 445:15.22 total time, 12:49:40 elapsed, state R
- Command exit code 0, no error

## Concepts
- Apple Music plist
- macOS plutil defaults
- osascript AppleScript
- process monitoring
- high CPU usage

## Files
- `/Users/davec/Library/Preferences/com.apple.Music.plist`

_Importance: 5 · Confidence: 1_
