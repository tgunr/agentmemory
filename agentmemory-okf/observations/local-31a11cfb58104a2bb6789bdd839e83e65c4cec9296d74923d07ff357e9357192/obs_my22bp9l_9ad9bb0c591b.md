---
type: CommandRun
title: SSH music library inspection on pve.local
description: Compared remote and local iTunes/Apple Music folders for Amos, Everlast, Rockin artists
resource: agentmemory://observation/obs_my22bp9l_9ad9bb0c591b
tags: ["iTunes/Apple Music library", "media folder configuration", "SSH remote file listing", "artist folder organization", "commandrun"]
timestamp: 2026-12-24T21:17:27.081750+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 3
confidence: 1
---
# Summary

Investigated whether specific artists exist in both remote PVE media library and local macOS Music library. Found Amos/Tori and Everlast locally but not remotely via grep, while Rockin' Jukebox exists only in local Apple Music. Confirmed the configured iTunes media folder path.

## Facts
- Ran ssh root@pve.local to list /alpha/media/itunes/Music/Media.localized/Music and Apple Music folders
- Remote Music folder contains 69 entries; remote grep for Amos/Everlast/Rockin returned no matches
- Local ~/Music/Music/Media.localized/Music contains Amos, Tori and Everlast
- Local ~/Music/Music/Media.localized/Apple Music contains Rockin' Jukebox
- com.apple.Music media-folder-url defaults to file:///Users/davec/Music/Music/Media.localized/
- Command completed with exit code 0 and no error

## Concepts
- iTunes/Apple Music library
- media folder configuration
- SSH remote file listing
- artist folder organization

## Files
- `/alpha/media/itunes/Music/Media.localized/Music`
- `/alpha/media/itunes/Music/Media.localized/Apple Music`
- `/Users/davec/Music/Music/Media.localized/Music`
- `/Users/davec/Music/Music/Media.localized/Apple Music`

_Importance: 3 · Confidence: 1_
