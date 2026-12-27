---
type: CommandRun
title: Python script parses .m4p music metadata from Rockin' Jukebox
description: Terminal command extracted MP4 ilst atoms from Apple Music files
resource: agentmemory://observation/obs_mxyswgau_7247a9a67cd6
tags: ["MP4 metadata parsing", "m4p audio files", "ilst atom", "Apple Music", "binary file parsing", "commandrun"]
timestamp: 2026-12-22T14:30:20.550929+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command executed a Python script to batch-parse metadata from protected Apple Music (.m4p) files in the Rockin' Jukebox directory. The script reads MP4 ilst atoms to extract title, album, artist, and date tags, and checks for embedded cover art. Results show all files are singles by Rockin' Jukebox with no cover art and 2026 release dates.

## Facts
- Command ran in /Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox
- Python script parsed all */*.m4p files using the struct module
- Extracted MP4 metadata atoms: ©day, sonm, soal, soar (checked ©nam, ©alb, ©ART)
- All files lack cover art (covr: False)
- Artist tag (soar) is "Rockin' Jukebox" for every file
- File sizes range from ~7.8 MB to ~9.7 MB
- ©day timestamps are 2026 dates (e.g., 2026-04-27T12:00:00Z, 2026-06-05T12:00:00Z)
- Tool output was truncated after several files

## Concepts
- MP4 metadata parsing
- m4p audio files
- ilst atom
- Apple Music
- binary file parsing

## Files
- `/Users/davec/Music/Music/Media.localized/Apple Music/Rockin' Jukebox`

_Importance: 5 · Confidence: 1_
