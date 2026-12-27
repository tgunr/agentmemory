---
type: CommandRun
title: SSH command found Apple Music database files on mini.local
description: Ran ls/find via SSH to locate *.musicdb files in user davec's Music directory
resource: agentmemory://observation/obs_my1h5tdt_8a96fbeb84a9
tags: ["Apple Music library", "musicdb database discovery", "SSH remote command execution", "音楽ライブラリ", "commandrun"]
timestamp: 2026-12-24T11:25:00.545369+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A terminal command was executed over SSH to mini.local to locate Apple Music database files. The initial ls failed due to incorrect escaping of a space in the group container path, but the find command successfully discovered multiple .musicdb files across the current Music Library and two previous library backups dated June 2025 and July 2026.

## Facts
- Executed SSH command on mini.local as user davec
- First ls command failed: group.com.apple.music.mig\ 2 path escaping issue (space in directory name)
- find command succeeded and located multiple Library.musicdb, Application.musicdb, and Library Preferences.musicdb files
- Primary library at /Users/davec/Music/Music/Music Library.musiclibrary/
- Previous libraries found from 2025-06-29 and 2026-07-13 in Previous Libraries.localized/
- Command exit code was 0, duration 11227ms, no error

## Concepts
- Apple Music library
- musicdb database discovery
- SSH remote command execution
- 音楽ライブラリ

## Files
- `/Users/davec/Music/Music/Music Library.musiclibrary/Library.musicdb`
- `/Users/davec/Music/Music/Music Library.musiclibrary/Application.musicdb`
- `/Users/davec/Music/Music/Music Library.musiclibrary/Library Preferences.musicdb`

_Importance: 4 · Confidence: 1_
