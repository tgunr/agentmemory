---
type: CommandRun
title: Query Apple Music library tracks via osascript
description: Enumerated all file tracks in library playlist 1 with cloud status, location, name, artist, bit rate, and kind
resource: agentmemory://observation/obs_my43e585_9984ee3eabd2
tags: ["Apple Music library", "osascript automation", "cloud status", "iTunes/Music track metadata", "commandrun"]
timestamp: 2026-12-26T07:22:53.045556+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

An osascript query enumerated the user's Apple Music library tracks, reporting cloud status, on-disk location, metadata, bit rate, and file kind. The library mixes matched purchased tracks (some with missing locations), one uploaded mp3, and numerous Apple Music subscription tracks. Output was truncated before completion.

## Facts
- Command ran osascript against Music app to dump every file track of library playlist 1
- Output includes cloud status, file location, track name, artist, bit rate, and kind per track
- Cloud statuses observed: matched, uploaded, subscription
- Matched tracks include A-Ha "Take On Me" (location present) and Tori Amos "Lust" / Everlast "Saving Grace (Theme)" (location missing value)
- Uploaded track: Orson Wells "The War Of The Worlds" mp3 at 128 kbps
- Subscription tracks are Apple Music AAC files (.m4p) by Rockin' Jukebox at 256 kbps with local paths under Apple Music folder
- Output was truncated mid-list; full library not captured

## Concepts
- Apple Music library
- osascript automation
- cloud status
- iTunes/Music track metadata

## Files
- `/tmp/hermes-music`

_Importance: 4 · Confidence: 1_
