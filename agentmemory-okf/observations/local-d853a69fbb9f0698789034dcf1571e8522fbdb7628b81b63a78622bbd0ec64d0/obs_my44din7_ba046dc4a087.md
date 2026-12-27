---
type: CommandRun
title: Checked Apple Music media folder locations and file counts
description: Compared configured media folder with home media folder
resource: agentmemory://observation/obs_my44din7_ba046dc4a087
tags: ["Apple Music", "media folder", "macOS defaults", "file counts", "commandrun"]
timestamp: 2026-12-26T07:50:23.395578+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

The configured Apple Music media folder is on the alpha volume and contains substantially more audio files than the home media folder. This indicates the library's media is primarily stored under /Volumes/alpha/media/itunes/Music/Media.localized rather than ~/Music/Music/Media.localized.

## Facts
- Apple Music media-folder-url is file:///Volumes/alpha/media/itunes/Music/Media.localized/
- /Volumes/alpha/media/itunes/Music/Media.localized contains 922 audio files (.m4a, .mp3, .m4p)
- ~/Music/Music/Media.localized contains 21 audio files (.m4a, .mp3, .m4p)
- Command completed successfully with exit code 0

## Concepts
- Apple Music
- media folder
- macOS defaults
- file counts

## Files
- `/Volumes/alpha/media/itunes/Music/Media.localized`
- `~/Music/Music/Media.localized`

_Importance: 5 · Confidence: 1_
