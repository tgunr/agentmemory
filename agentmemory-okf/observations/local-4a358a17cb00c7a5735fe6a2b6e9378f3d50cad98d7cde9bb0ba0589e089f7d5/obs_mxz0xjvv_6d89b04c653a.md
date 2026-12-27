---
type: CommandRun
title: Inspected archive and extracted YouTube Music playlist IDs
description: Terminal command read archive edges and queried a YouTube Music playlist with yt-dlp.
resource: agentmemory://observation/obs_mxz0xjvv_6d89b04c653a
tags: ["yt-dlp", "YouTube Music playlist", "flat playlist", "video ID extraction", "shell command", "commandrun"]
timestamp: 2026-12-22T18:15:08.779739+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

The terminal command inspected the first and last five lines of the local archive and used yt-dlp to list IDs from a YouTube Music playlist. The playlist query returned 48 entries with three duplicate IDs, yielding 45 unique videos. This likely supports tracking or deduplicating music ingestion.

## Facts
- Inspected /Volumes/alpha/media/newmusic/.archive.txt with head -5 and tail -5; its lines include youtube-prefixed video ID entries.
- Archive head IDs were xuDVjp0WYGI, 9zwYG3vnhkk, qrkHll1UgXo, 3hlHfq6fjDk, and 8vxE12lQ9m0; tail IDs were OVOdN6jjsg4, mc61MtW6EiI, x2UO9uC13E4, 4CgnWCFuFn0, and W9HQWG4NSsE.
- Queried YouTube Music playlist list=PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD using yt-dlp --flat-playlist --print '%(id)s' from /tmp with stderr suppressed.
- yt-dlp output was numbered with nl and contained 48 entries; exit code was 0.
- Duplicate playlist IDs: PV417yHd9gg at entries 15 and 42, qimdgXy_xE8 at entries 20 and 34, and bQUi08F6ZiM at entries 25 and 36; 45 unique IDs total.

## Concepts
- yt-dlp
- YouTube Music playlist
- flat playlist
- video ID extraction
- shell command

## Files
- `/Volumes/alpha/media/newmusic/.archive.txt`

_Importance: 4 · Confidence: 1_
