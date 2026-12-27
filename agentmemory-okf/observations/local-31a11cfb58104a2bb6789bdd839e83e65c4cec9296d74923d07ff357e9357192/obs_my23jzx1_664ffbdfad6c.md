---
type: CommandRun
title: Explored macOS Music library directory structure
description: Terminal ls command listing Music/Media.localized contents and disk usage
resource: agentmemory://observation/obs_my23jzx1_664ffbdfad6c
tags: ["macOS Music library", "ファイルシステム", "filesystem directory listing", "commandrun"]
timestamp: 2026-12-24T21:51:53.749796+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 3
confidence: 1
---
# Summary

A terminal command was run to inspect the macOS Music library directory structure under /Users/davec/Music. The listing confirmed the Media.localized layout with Apple Music and Music subdirectories, showed artist folders and m4a files with sizes and dates, and reported disk usage at 41% capacity on the system data volume.

## Facts
- Command executed: ls -le ~/Music/Music/Media.localized and related paths, exit code 0
- User home directory: /Users/davec
- Media.localized contains: Apple Music, Automatically Add to Music.localized, Music directories
- Music library has artist folders including Amos, Tori and Everlast with .m4a audio files
- Sample file: 05 Lust.m4a (8,721,454 bytes) under Amos, Tori/to venus and back - venus orbiting
- Sample file: 01 Saving Grace (Theme).m4a (6,936,941 bytes) under Everlast/Saving Grace (Theme) - Single
- Filesystem /dev/disk3s5: 1.8Ti total, 735Gi used, 1.0Ti available, 41% capacity, mounted on /System/Volumes/Data

## Concepts
- macOS Music library
- ファイルシステム
- filesystem directory listing

## Files
- `/Users/davec/Music/Music/Media.localized`
- `/Users/davec/Music/Music/Media.localized/Music`

_Importance: 3 · Confidence: 1_
