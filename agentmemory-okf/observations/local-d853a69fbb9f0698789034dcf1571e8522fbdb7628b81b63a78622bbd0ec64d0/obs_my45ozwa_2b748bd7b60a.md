---
type: CommandRun
title: Inspected Apple Music preferences and defaults domains
description: Ran terminal command to probe Music plist, library preferences, and defaults domains
resource: agentmemory://observation/obs_my45ozwa_2b748bd7b60a
tags: ["Apple Music preferences", "macOS defaults domains", "Music Library.musiclibrary Preferences", "commandrun"]
timestamp: 2026-12-26T08:27:18.586569+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

A terminal command was run to investigate Apple Music configuration by searching plist files for organization/copy settings, listing the Music Library preferences directory, and dumping relevant defaults domains. The output confirmed Music preferences exist across multiple com.apple.Music and com.apple.iTunes domains, and the library preferences folder contains large History.dat and Queue.dat files. This matters for understanding how Apple Music stores library state and organization settings on macOS.

## Facts
- Command executed on user device with exit code 0 and no error
- ~/Music/Music/"Music Library.musiclibrary"/Preferences/ contains History.dat (1,445,336 bytes) and Queue.dat (32,318,661 bytes)
- Defaults domains include com.apple.Music, com.apple.Music.eq, com.apple.iTunes, com.apple.itunescloud, com.apple.itunescloud.daemon, com.apple.itunescloudd, com.apple.itunesstored, com.apple.sonic.music
- plist grep for organized/copyFiles keywords produced no visible output before the library listing

## Concepts
- Apple Music preferences
- macOS defaults domains
- Music Library.musiclibrary Preferences

## Files
- `~/Library/Preferences/com.apple.Music.plist`
- `~/Music/Music/"Music Library.musiclibrary"/Preferences/`

_Importance: 4 · Confidence: 1_
