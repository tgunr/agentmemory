---
type: CommandRun
title: yt-dlp YouTube Music playlist download failed - playlist does not exist
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxyslc46_1ecfd5227d60
tags: ["yt-dlp", "YouTube Music playlist download", "command execution failure", "commandrun"]
timestamp: 2026-12-22T14:21:41.910758+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 4
confidence: 1
---
# Summary

A terminal command using yt-dlp attempted to download a YouTube Music playlist as MP3 audio files, but YouTube reported the playlist does not exist after redirecting from music.youtube.com to www.youtube.com. The command exited with code 1 and no download archive was created. The operation was flagged for attempting deletion in a root path but auto-approved.

## Facts
- Command attempted to download YouTube Music playlist as MP3 using yt-dlp with audio quality 0
- Playlist URL: https://music.youtube.com/playlist?list=RDTMAK5uy_nilrsVWxrKskY0ZUpVZ3zpB0u4LwWTVJ4
- YouTube redirected from music.youtube.com to www.youtube.com and reported the playlist does not exist
- Command exit code was 1; no /tmp/probe_archive.txt was created
- Could not remove /tmp/cc-render-admin.err: Operation not permitted
- Command was flagged for delete in root path and auto-approved by smart approval
- Tool call ID: call_a4d0f1d8a170bcee14f9a9da; duration: 2023ms

## Concepts
- yt-dlp
- YouTube Music playlist download
- command execution failure

## Files
- `/tmp/probe_archive.txt`
- `/Volumes/alpha/media/newmusic`

_Importance: 4 · Confidence: 1_
