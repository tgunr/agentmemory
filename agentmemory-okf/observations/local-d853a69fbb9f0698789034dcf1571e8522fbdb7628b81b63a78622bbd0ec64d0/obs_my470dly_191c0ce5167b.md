---
type: CommandRun
title: Python script analyzes iTunes library export against track status dump
description: Ran in /tmp/hermes-music via terminal heredoc, processed 42109 tracks
resource: agentmemory://observation/obs_my470dly_191c0ce5167b
tags: ["iTunes library export parsing", "plistlib track analysis", "Apple Music AAC status matching", "music library synchronization state", "commandrun"]
timestamp: 2026-12-26T09:04:09.190239+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

A Python script was run via terminal to cross-reference an iTunes Music library export (library_export.xml) with a track status dump (libdump.txt). It parsed 42109 tracks, matched them by Persistent ID, and counted them by Matched/Purchased/Apple Music AAC/status combinations. The output reveals the library's synchronization state, with most tracks being matched or uploaded, and a smaller portion under subscription or purchased status.

## Facts
- Executed python3 heredoc to parse libdump.txt and library_export.xml
- Loaded 42109 track IDs and 42109 statuses, aligned them by index
- Top category: 16112 tracks Matched=True, Purchased=False, not Apple Music AAC, status='matched'
- Other major categories: 9992 matched/non-purchased, 9897 uploaded, 5489 subscription Apple Music AAC, 467 purchased
- Minor categories include 98+27 'no longer available' and 25 subscription
- Command was flagged for heredoc script execution but auto-approved by saved 'always' approval
- Exit code 0, no error, duration 2904ms

## Concepts
- iTunes library export parsing
- plistlib track analysis
- Apple Music AAC status matching
- music library synchronization state

## Files
- `/tmp/hermes-music/libdump.txt`
- `/tmp/hermes-music/library_export.xml`

_Importance: 5 · Confidence: 1_
