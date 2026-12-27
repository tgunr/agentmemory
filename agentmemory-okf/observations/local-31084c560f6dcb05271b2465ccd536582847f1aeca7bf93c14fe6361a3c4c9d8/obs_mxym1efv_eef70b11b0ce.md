---
type: CommandRun
title: Started yt-dlp background download of YouTube Music playlist
description: Download playlist audio as MP3 into /Volumes/alpha/media/newmusic/
resource: agentmemory://observation/obs_mxym1efv_eef70b11b0ce
tags: ["yt-dlp", "YouTube Music playlist download", "audio extraction MP3", "commandrun"]
timestamp: 2026-12-22T11:18:14.107933+00:00
source: agentmemory
session_id: local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
importance: 5
confidence: 1
---
# Summary

A background yt-dlp process was launched to download a YouTube Music playlist as MP3 audio files into /Volumes/alpha/media/newmusic/, organized by playlist title with numbered track filenames. The process runs with retries, sleep between requests, and an archive file to avoid re-downloading. Completion will be notified automatically.

## Facts
- Command: yt-dlp -x --audio-format mp3 --audio-quality 0 --ignore-errors --no-simulate --sleep-requests 1 --retries 10 --fragment-retries 10 --no-overwrites
- Output template: /Volumes/alpha/media/newmusic/%(playlist_title)s/%(playlist_index)02d - %(title)s.%(ext)s
- Download archive: /Volumes/alpha/media/newmusic/.archive.txt
- Source URL: https://music.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU
- Background process session_id: proc_0245a5e7dcf8, pid: 3668815
- Log file: /tmp/ytdlp_playlist.log
- notify_on_complete: true

## Concepts
- yt-dlp
- YouTube Music playlist download
- audio extraction MP3

## Files
- `/Volumes/alpha/media/newmusic/.archive.txt`
- `/tmp/ytdlp_playlist.log`

_Importance: 5 · Confidence: 1_
