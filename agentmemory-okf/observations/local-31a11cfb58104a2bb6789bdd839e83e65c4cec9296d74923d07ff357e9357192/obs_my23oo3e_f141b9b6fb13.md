---
type: CommandRun
title: Parsed Apple Music defaults bookmarks to extract media paths
description: Exported com.apple.Music plist and decoded NSURL bookmark data via Python
resource: agentmemory://observation/obs_my23oo3e_f141b9b6fb13
tags: ["macOS defaults plist parsing", "NSURL bookmark data", "Apple Music library path", "com.apple.app-sandbox bookmark", "commandrun"]
timestamp: 2026-12-24T21:55:31.706635+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

A Python one-liner exported the com.apple.Music defaults domain as a plist and extracted printable strings from three bookmark fields. The output reveals the Music app's last root directory points to a Samba share (/Volumes/alpha via smb://davec@SAMBA/alpha), while the library and media bookmarks resolve to local paths under /users/davec/music/music/. This confirms the user's Music library and media folder locations and their network volume history.

## Facts
- Command exported Apple Music defaults and parsed plist bookmark data for NSOSPLastRootDirectory, library-bookmark, and media-folder-bookmark
- NSOSPLastRootDirectory (1068 bytes) contains paths: /Volumes/alpha/, smb://davec@SAMBA/alpha, Macintosh HD, file:///Volumes/alpha/
- library-bookmark decodes to /users/davec/music/music/music library.musiclibrary
- media-folder-bookmark decodes to /users/davec/music/music/media.localized
- Both bookmarks include sandbox read-write com.apple.app-sandbox entitlement data
- Command executed with exit code 0 and no error; auto-approved via saved 'always' approval for heredoc script execution

## Concepts
- macOS defaults plist parsing
- NSURL bookmark data
- Apple Music library path
- com.apple.app-sandbox bookmark

## Files
- `com.apple.Music defaults domain`

_Importance: 5 · Confidence: 1_
