---
type: CommandRun
title: SSH disk and Music library inspection on mini.local
description: Ran df and listed Music.app media/cache directories via SSH
resource: agentmemory://observation/obs_my1h32n6_15bbc5f5b007
tags: ["SSH remote execution", "macOS Music.app media library", "Music.app cache and playback sessions", "macOS filesystem disk usage", "commandrun"]
timestamp: 2026-12-24T11:22:52.578736+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

An SSH command was run on mini.local to inspect available disk space and the local Music.app media library and caches. The disk is 41% full with 1.1Ti available. The Music library contains a small number of tracks from Tori Amos and Everlast, while Music.app caches hold several megabytes of SQLite cache files and artwork cache directories, indicating recent playback or library activity.

## Facts
- Command executed over SSH on mini.local with exit code 0 and 895ms duration
- Filesystem /dev/disk3s5: 1.8Ti total, 731Gi used, 1.1Ti available, 41% capacity, mounted on /System/Volumes/Data
- Music library at ~/Music/Music/Media.localized/Music contains artists "Amos, Tori" and "Everlast"
- Tori Amos track: to venus and back - venus orbiting/05 Lust.m4a (8,721,454 bytes)
- Everlast track: Saving Grace (Theme) - Single/01 Saving Grace (Theme).m4a (6,936,941 bytes)
- Music.app cache at ~/Library/Caches/com.apple.Music includes Cache.db (6.3MB), Cache.db-wal (~3MB), fsCachedData, HSTS.plist, MusicUIArtworkCache, MusicUIVideoArtworkCache
- ~/Library/Application Support/Music contains a PlaybackSessions directory

## Concepts
- SSH remote execution
- macOS Music.app media library
- Music.app cache and playback sessions
- macOS filesystem disk usage

## Files
- `/Users/davec/Music/Music/Media.localized/Music`
- `/Users/davec/Library/Caches/com.apple.Music`
- `/Users/davec/Library/Application Support/Music`

_Importance: 4 · Confidence: 1_
