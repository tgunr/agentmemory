---
type: CommandRun
title: MP3 tag audit script failed on missing cover art
description: Inspected ID3 metadata on 118 MP3s in /alpha/media/music/Rockin Jukebox
resource: agentmemory://observation/obs_mxyu5hac_4e11b69f0a82
tags: ["MP3 ID3 tags", "mutagen", "APIC cover art", "commandrun"]
timestamp: 2026-12-22T15:05:21.348219+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A Python script using mutagen scanned all MP3 files in /alpha/media/music/Rockin Jukebox and found every file lacks APIC: cover art despite having basic ID3 tags. It then crashed when attempting to read .data from a None APIC: value, exiting with code 1 before completing the per-file report.

## Facts
- Directory /alpha/media/music/Rockin Jukebox contains 118 MP3 files
- All 118 files have TIT2, TPE1, TALB, and TPE2 tags present, but all are missing APIC: embedded cover art
- Script crashed with AttributeError: 'NoneType' object has no attribute 'data' at line 17
- Exit code 1, status error, duration 932 ms
- Command was auto-approved by a saved 'always' approval for heredoc script execution

## Concepts
- MP3 ID3 tags
- mutagen
- APIC cover art

## Files
- `/alpha/media/music/Rockin Jukebox`

_Importance: 4 · Confidence: 1_
