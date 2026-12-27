---
type: CommandRun
title: Inspected macOS Music folder metadata and playback log
description: SSH to mini.local checked Music folder timestamps and grepped /tmp/music_log_all.txt around 03:29.
resource: agentmemory://observation/obs_my1is00u_e7a5ae3085d5
tags: ["macOS Music library", "Media.localized", "file timestamps and inodes", "SSH remote command", "Music playback logging", "commandrun"]
timestamp: 2026-12-24T12:10:15.198406+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

An SSH command on mini.local inspected metadata for macOS Music folders and searched /tmp/music_log_all.txt for playback events near 03:29. It found a newly created Amos, Tori folder at 03:29:17 and two Music playback log lines showing route selection with count=1. This correlates folder/library changes with a playback routing event.

## Facts
- Remote stat commands reported /Users/davec/Music/Music birth 2024-11-11 11:46:31, mtime 2026-04-04 09:45:21, inode 96147.
- /Users/davec/Music/Music/Media.localized had birth 2024-11-11 11:46:31, mtime 2026-12-24 05:23:43, inode 96148.
- /Users/davec/Music/Music/Media.localized/Music had birth 2026-04-09 15:40:30, mtime 2026-12-24 05:35:11, inode 326184335.
- /Users/davec/Music/Music/Media.localized/Music/Amos, Tori was created 2026-12-24 03:29:17 and last modified 2026-12-24 03:29:27, inode 972537718.
- /Users/davec/Music/Music/Media.localized/Music/Everlast had birth and mtime 2026-04-09 15:40:30, inode 326184336.
- /Users/davec/Music/Music/Media.localized/Apple Music had birth and mtime 2026-09-06 08:36:52, inode 780150476.
- /Users/davec/Music/Music/Music Library.musiclibrary had birth 2024-11-11 11:46:31, mtime 2026-12-24 05:26:12, inode 96276.
- Grep of /tmp/music_log_all.txt around 03:29:15-19 found line 15502 at 2026-12-24 03:29:15.418: Df Music[34799:20c903d] [com.apple.amp.mediaplaybackcore:Playback] PlaybackEngine: routingController:pickedRoutesDidChange: count=1.
- Line 15503 at 2026-12-24 03:29:15.421 recorded PlaybackEngine: First route: [REDACTED].

## Concepts
- macOS Music library
- Media.localized
- file timestamps and inodes
- SSH remote command
- Music playback logging

## Files
- `/Users/davec/Music/Music`
- `/Users/davec/Music/Music/Media.localized`
- `/Users/davec/Music/Music/Media.localized/Music`
- `/Users/davec/Music/Music/Media.localized/Music/Amos, Tori`
- `/Users/davec/Music/Music/Media.localized/Music/Everlast`
- `/Users/davec/Music/Music/Media.localized/Apple Music`
- `/Users/davec/Music/Music/Music Library.musiclibrary`
- `/tmp/music_log_all.txt`

_Importance: 5 · Confidence: 1_
