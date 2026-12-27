---
type: CommandRun
title: Extract unarchived video IDs from YouTube Music playlist
description: Terminal command using yt-dlp to fetch playlist IDs and filter out already-archived tracks
resource: agentmemory://observation/obs_mxz0xp1i_68f08facd4f3
tags: ["yt-dlp playlist extraction", "YouTube Music", "archive filtering with grep process substitution", "bash sort -u deduplication", "commandrun"]
timestamp: 2026-12-22T18:15:15.462987+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

The command pulled IDs from a YouTube Music playlist and subtracted tracks already recorded in the local archive file, producing a clean list of new candidate IDs for downstream downloading. This supports a music acquisition workflow where only unarchived content is processed next.

## Facts
- Used yt-dlp with --flat-playlist and --print to list video IDs from a YouTube Music playlist (list=PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD)
- Raw IDs were written to /tmp/pl_ids.txt and filtered with grep -vxF against /Volumes/alpha/media/newmusic/.archive.txt, which contains previously archived track entries keyed by second field
- Final deduplicated output contained 41 video IDs, exit code 0, duration about 2201 ms
- Process substitution and sort -u were used to remove duplicates and archive matches

## Concepts
- yt-dlp playlist extraction
- YouTube Music
- archive filtering with grep process substitution
- bash sort -u deduplication

## Files
- `/tmp/pl_ids.txt`
- `/Volumes/alpha/media/newmusic/.archive.txt`

_Importance: 4 · Confidence: 1_
