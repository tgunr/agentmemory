---
type: CommandRun
title: Checked playlist archive overlap and script location
description: Terminal command verifying download_playlist.sh and archive membership
resource: agentmemory://observation/obs_mxz1qak7_b11ff7d02c15
tags: ["shell scripting", "archive membership check", "playlist overlap analysis", "commandrun"]
timestamp: 2026-12-22T18:37:29.719236+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 5
confidence: 1
---
# Summary

A terminal command was run to locate download_playlist.sh, inspect the archive file at /Volumes/alpha/media/newmusic/.archive.txt, and check for overlaps between archived video IDs and a playlist. The script was found and is executable; the archive has 144 entries but shares no IDs with the current playlist, and none of the spot-checked video IDs appear in the archive.

## Facts
- download_playlist.sh exists at /home/davec/.local/bin/download_playlist.sh and is executable
- /Volumes/alpha/media/newmusic/.archive.txt contains 144 lines
- Overlap between archive IDs and playlist IDs is 0
- None of the tested video IDs (ieXn7Tb7IoA, UePCDkouNf8, k2ANB6oh09Y, PEy6968xO-I, TjmOGtTBU78, qRO7Kh2SD30, 9nraC4mRlzY, qQveXNnbkN8, utFb4VbTMvY, --LeQjpyHp8) are present in the archive
- Archive entries follow the format "youtube VIDEO_ID"

## Concepts
- shell scripting
- archive membership check
- playlist overlap analysis

## Files
- `/home/davec/.local/bin/download_playlist.sh`
- `/Volumes/alpha/media/newmusic/.archive.txt`

_Importance: 5 · Confidence: 1_
