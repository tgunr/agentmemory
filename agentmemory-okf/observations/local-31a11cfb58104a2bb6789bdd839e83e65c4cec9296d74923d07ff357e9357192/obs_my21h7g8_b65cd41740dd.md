---
type: CommandRun
title: Explored Apple Music library structure on macOS
description: User ran terminal command to inspect Music library paths and database
resource: agentmemory://observation/obs_my21h7g8_b65cd41740dd
tags: ["Apple Music library", "macOS defaults", "plutil", "Media.localized", "commandrun"]
timestamp: 2026-12-24T20:53:44.312762+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 4
confidence: 1
---
# Summary

An exploration command was executed to locate the Apple Music library on a macOS system. The ls output confirmed artist folders exist under /Users/davec/Music/Music/Media.localized/Music, and defaults read revealed the media folder bookmark and URL. The attempt to parse Application.musicdb with plutil failed because it is not a property list file.

## Facts
- Music media folder located at /Users/davec/Music/Music/Media.localized/
- com.apple.Music defaults show media-folder-url = file:///Users/davec/Music/Music/Media.localized/
- Artist directories found: Amos, Tori and Everlast under Media.localized/Music
- Application.musicdb is not a valid plist; plutil -p failed with unexpected character error
- Command exit code was 1 due to the plutil portion failing

## Concepts
- Apple Music library
- macOS defaults
- plutil
- Media.localized

## Files
- `/Users/davec/Music/Music/Media.localized/Music`
- `/Users/davec/Music/Music/Music Library.musiclibrary/Application.musicdb`

_Importance: 4 · Confidence: 1_
