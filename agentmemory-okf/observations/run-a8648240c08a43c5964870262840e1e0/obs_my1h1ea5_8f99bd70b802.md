---
type: CommandRun
title: Listed iTunes Music libraries locally and on mini.local
description: Terminal command compared /alpha/music and remote Media.localized directory via SSH
resource: agentmemory://observation/obs_my1h1ea5_8f99bd70b802
tags: ["iTunes library", "Music library", "SSH remote directory listing", "Media.localized", "commandrun"]
timestamp: 2026-12-24T11:21:34.349772+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

A terminal command listed the local /alpha/music directory and used SSH to list the Media.localized directory on mini.local. The local directory is an iTunes/Plex music library owned by plex, while the remote one belongs to user davec and contains standard Apple Music folder structure. This appears to be reconnaissance of music library locations across machines.

## Facts
- Local /alpha/music owned by plex:plex, contains iTunes Library.itl, iTunes Music Library.xml, Music Library.musiclibrary, Music folder
- Remote mini.local has Media.localized at /Users/davec/Music/Music/Media.localized owned by davec:staff
- Media.localized contains .localized, Apple Music, Automatically Add to Music.localized, and Music subdirectories
- Command completed successfully in 748ms with no error

## Concepts
- iTunes library
- Music library
- SSH remote directory listing
- Media.localized

## Files
- `/alpha/music`
- `/Users/davec/Music/Music/Media.localized`

_Importance: 3 · Confidence: 1_
