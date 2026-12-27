---
type: CommandRun
title: SSH directory listing of mini.local Music folder
description: Ran ls -la on ~/Music/Music/ via SSH to inspect music library structure
resource: agentmemory://observation/obs_my1jit2a_9e26af42bc5e
tags: ["SSH remote file listing", "Apple Music library organization", "音楽ライブラリ構造", "commandrun"]
timestamp: 2026-12-24T12:31:05.890806+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

Executed an SSH command to mini.local to explore the Music directory structure, revealing an active Apple Music library, archived previous libraries from 2025-2026, and media files organized by artist. The Everlast single "Saving Grace (Theme)" was located with its audio file present.

## Facts
- Connected to mini.local via SSH and listed ~/Music/Music/ directory contents
- Directory contains Media.localized, Music Library.musiclibrary, Previous Libraries.localized, and .DS_Store
- Previous Libraries.localized holds backups: Music Library [2025-06-29 8.53.43].musiclibrary and Music Library [2026-07-13 10.21.55].musiclibrary
- Media.localized/Music contains artist folders including Amos, Tori and Everlast
- Everlast/Saving Grace (Theme) - Single/ contains one file: 01 Saving Grace (Theme).m4a (6,936,941 bytes)
- Command completed successfully with exit_code 0 and no error

## Concepts
- SSH remote file listing
- Apple Music library organization
- 音楽ライブラリ構造

## Files
- `~/Music/Music/`
- `~/Music/Music/Media.localized/Music/Everlast/Saving Grace (Theme) - Single/01 Saving Grace (Theme).m4a`

_Importance: 3 · Confidence: 1_
