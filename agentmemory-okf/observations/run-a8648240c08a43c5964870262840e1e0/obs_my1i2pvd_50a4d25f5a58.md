---
type: CommandRun
title: Inspected macOS Music library over SSH
description: Remote listing of Media.localized and audio files on mini.local
resource: agentmemory://observation/obs_my1i2pvd_50a4d25f5a58
tags: ["macOS Music library", "SSH remote command", "Media.localized", "m4a and m4p audio files", "commandrun"]
timestamp: 2026-12-24T11:50:35.641032+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 2
confidence: 1
---
# Summary

The agent probed a remote macOS music library to understand its structure and available audio files. The listing confirmed Media.localized holds Apple Music and Music subdirectories with .m4p and .m4a tracks, though the full output was truncated.

## Facts
- Ran an SSH terminal command to mini.local listing ~/Music/Music/Media.localized and all files under it while excluding .localized paths.
- The Media.localized directory contains .Media Preferences.plist, an Apple Music directory, and a Music directory.
- Apple Music/Rockin' Jukebox contains multiple single-track .m4p files, including Maria and She was my summer in 69.
- Music/Amos, Tori contains 05 Lust.m4a and a .DS_Store; Music/Everlast contains Saving Grace (Theme) - Single/01 Saving Grace (Theme).m4a.
- The command output was truncated after the Apple Music file list.

## Concepts
- macOS Music library
- SSH remote command
- Media.localized
- m4a and m4p audio files

## Files
- `/Users/davec/Music/Music/Media.localized`
- `/Users/davec/Music/Music/Media.localized/.Media Preferences.plist`

_Importance: 2 · Confidence: 1_
