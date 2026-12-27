---
type: CommandRun
title: Apple Music library inspection via terminal
description: Inspected Music plist, media folder, and musiclibrary database files on macOS
resource: agentmemory://observation/obs_my21rwmt_2a8635822d1d
tags: ["Apple Music library", "macOS defaults", "SQLite database inspection", "commandrun"]
timestamp: 2026-12-24T21:02:03.509455+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Apple Music configuration and library on a macOS user device. It confirmed the media folder is ~/Music/Music/Media.localized/, listed timestamps for library files, attempted to open Library.musicdb as read-only SQLite but received "file is not a database", and found no references to /Volumes/alpha in Music-related directories.

## Facts
- Terminal command ran for 15148 ms, exit code 0, status ok, no error
- Apple Music plist at /Users/davec/Library/Preferences/com.apple.Music.plist last modified Dec 24 14:16:20 2026
- defaults read com.apple.Music media-folder-url returned file:///Users/davec/Music/Music/Media.localized/
- Music library located at /Users/davec/Music/Music/Music Library.musiclibrary/
- Library.musicdb is not a valid SQLite database; read-only open returned ERR file is not a database
- Other musiclibrary files include Application.musicdb, Extras.itdb, Genius.itdb, Library Preferences.musicdb, Preferences.plist, sentinel
- No matches found for /Volumes/alpha in Music Group Containers, Application Support, or Music directory

## Concepts
- Apple Music library
- macOS defaults
- SQLite database inspection

## Files
- `/Users/davec/Library/Preferences/com.apple.Music.plist`
- `/Users/davec/Music/Music/Media.localized/`
- `/Users/davec/Music/Music/Music Library.musiclibrary/Library.musicdb`
- `/Users/davec/Music/Music/Music Library.musiclibrary/Application.musicdb`

_Importance: 4 · Confidence: 1_
