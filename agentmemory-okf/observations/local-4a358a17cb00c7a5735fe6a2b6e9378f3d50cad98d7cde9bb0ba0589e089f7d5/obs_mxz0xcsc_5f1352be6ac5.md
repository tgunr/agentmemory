---
type: CommandRun
title: yt-dlp flat-playlist listing of YouTube Music playlist
description: Retrieved ~55 track IDs/titles from playlist PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD
resource: agentmemory://observation/obs_mxz0xcsc_5f1352be6ac5
tags: ["yt-dlp", "YouTube Music playlist", "flat-playlist enumeration", "commandrun"]
timestamp: 2026-12-22T18:14:59.580978+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

Successfully enumerated the playlist's available videos using yt-dlp in flat-playlist mode, producing ID/title pairs. The playlist is music-focused with heavy Three Dog Night content and contains duplicate entries; 10 videos were unavailable/hidden. This listing can be used to drive subsequent downloads or metadata processing.

## Facts
- Playlist URL: https://music.youtube.com/playlist?list=PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD (redirected to youtube.com)
- 10 unavailable videos hidden by YouTube
- Command used --flat-playlist --print '%(id)s\t%(title)s'
- Returned ~55 tracks including duplicates (e.g., "The Family Of Man", "Try A Little Tenderness", "Out In The Country", "Play Something Sweet", "One")
- Artists appear to be Three Dog Night-heavy (Never Been To Spain, An Old Fashioned Love Song, Mama Told Me, Joy To The World, etc.)
- Exit code 0, no error

## Concepts
- yt-dlp
- YouTube Music playlist
- flat-playlist enumeration

## Files
- `/tmp`

_Importance: 4 · Confidence: 1_
