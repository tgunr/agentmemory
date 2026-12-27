---
type: CommandRun
title: YouTube Music playlist downloaded via yt-dlp
description: Ran download_playlist.sh for a Three Dog Night playlist on /Volumes/alpha/media/newmusic
resource: agentmemory://observation/obs_mxz245nr_27f7eb59a628
tags: ["yt-dlp", "YouTube Music playlist download", "MP3 archiving", "ダウンロードプレイリスト", "commandrun"]
timestamp: 2026-12-22T18:48:16.551805+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 5
confidence: 1
---
# Summary

A shell command listed a Three Dog Night MP3 directory, reported 220M total size and 179 archive entries, then ran download_playlist.sh using yt-dlp 2026.12.12 to download a YouTube Music playlist as MP3s into /Volumes/alpha/media/newmusic. The command completed successfully with no error message.

## Facts
- Terminal command executed with status ok, duration 32370 ms, no error
- Directory /Volumes/alpha/media/newmusic/Three Dog Night： The Best And The Greatest Hits/ contains MP3 files such as Never Been To Spain, Joy To The World, and Celebrate
- Total size of /Volumes/alpha/media/newmusic is 220M
- /Volumes/alpha/media/newmusic/.archive.txt contains 179 entries
- yt-dlp version 2026.12.12 at /home/davec/.local/bin/yt-dlp was used
- Playlist URL: https://music.youtube.com/playlist?list=PL7geoeWeH7nRFVskaMzqRkk-6liswEVkD
- Output format mp3, archive path /Volumes/alpha/media/newmusic/.archive.txt
- Script /home/davec/.local/bin/download_playlist.sh was invoked

## Concepts
- yt-dlp
- YouTube Music playlist download
- MP3 archiving
- ダウンロードプレイリスト

## Files
- `/Volumes/alpha/media/newmusic/.archive.txt`
- `/home/davec/.local/bin/download_playlist.sh`
- `/home/davec/.local/bin/yt-dlp`

_Importance: 5 · Confidence: 1_
