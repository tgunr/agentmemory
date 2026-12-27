---
type: CommandRun
title: Inspected Music.app scripting dictionary via sdef
description: Ran terminal grep on sdef output for cloud, download, location, kind, bit rate, enabled terms
resource: agentmemory://observation/obs_my41oahy_238dec999f54
tags: ["AppleScript sdef", "Music.app automation", "macOS scripting", "iCloud Music Library", "commandrun"]
timestamp: 2026-12-26T06:34:47.206433+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

A terminal command extracted relevant terminology entries from the Music.app scripting definition (sdef), revealing AppleScript-accessible properties and commands for cloud tracks, downloads, file locations, and bit rates. This matters for understanding how to programmatically interact with Music.app, particularly for detecting iCloud status and local file locations of tracks.

## Facts
- Command: sdef /System/Applications/Music.app | grep -n -i -E 'cloud|downloaded|location|kind|bit rate|enabled' | head -40
- Terminal tool status: ok, duration 211ms, no error
- Music.app sdef defines download command (code hookDwnl) to download a cloud track or playlist
- Track property cloud status (code pClS, type eClS, read-only) indicates iCloud status of the track
- Track property downloaded (code pDlA, boolean, read-only) indicates whether artwork was downloaded by Music
- Track property location (code pLoc, type file, read-only) gives the file location of a track
- Track property bit rate (code pBRt, type integer, read-only) gives bit rate in kbps
- Track property kind (code pKnd, type integer) describes kind or purpose
- Downloader account (pDAI) and downloader name (pDNm) properties exist for downloaded tracks

## Concepts
- AppleScript sdef
- Music.app automation
- macOS scripting
- iCloud Music Library

## Files
- `/System/Applications/Music.app`

_Importance: 3 · Confidence: 1_
