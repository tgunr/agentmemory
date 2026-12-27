---
type: CommandRun
title: Set up plex-cleanup workspace and surveyed /alpha/media/music file types
description: Created working dir, copied track data files, listed non-audio file extensions in music library
resource: agentmemory://observation/obs_my03bzg1_236469ffefc9
tags: ["Plex media library cleanup", "audio format filtering", "file type inventory", "音楽ライブラリ整理", "commandrun"]
timestamp: 2026-12-23T12:10:07.537912+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A shell command set up a Plex cleanup workspace at /home/davec/plex-cleanup, copied two track data files (JSONL and TSV) into it, then surveyed /alpha/media/music. The survey found only 3 top-level files but many non-audio files recursively, dominated by 545 m4p files, indicating the library contains protected iTunes AAC files alongside other media artifacts. Permission errors blocked access to macOS Spotlight metadata directories.

## Facts
- Created directory /home/davec/plex-cleanup
- Copied /tmp/all_tracks_with_tags.jsonl (14,902,885 bytes) and /tmp/plex_all_tracks.tsv (6,231,686 bytes) into /home/davec/plex-cleanup/
- /alpha/media/music maxdepth 1 contains 3 files: .DS_Store, .VolumeIcon.icns, .apdisk
- Non-audio files in /alpha/media/music include 545 m4p, 261 jpg, 176 ipa, 122 ini, 90 db, 25 m4v, plus pdf, m4r, psd, plist, ico, icns, xml
- find reported Permission denied for /alpha/media/music/.Spotlight-V100/Store-V1 and Store-V2
- Command completed with exit code 0 and no error

## Concepts
- Plex media library cleanup
- audio format filtering
- file type inventory
- 音楽ライブラリ整理

## Files
- `/home/davec/plex-cleanup/all_tracks_with_tags.jsonl`
- `/home/davec/plex-cleanup/plex_all_tracks.tsv`
- `/alpha/media/music`

_Importance: 5 · Confidence: 1_
