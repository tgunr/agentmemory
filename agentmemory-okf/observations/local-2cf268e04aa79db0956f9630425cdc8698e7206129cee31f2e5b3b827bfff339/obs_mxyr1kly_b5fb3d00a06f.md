---
type: CommandRun
title: YouTube Music playlist download timed out after partial download
description: download_playlist.sh with yt-dlp 2026.12.12, 150s timeout (RC=124)
resource: agentmemory://observation/obs_mxyr1kly_b5fb3d00a06f
tags: ["yt-dlp", "YouTube Music playlist download", "timeout handling", "download archive", "commandrun"]
timestamp: 2026-12-22T13:38:20.182481+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 4
confidence: 1
---
# Summary

The terminal executed a YouTube Music playlist download script using yt-dlp. The process hit the 150-second timeout (RC=124) before finishing, but several tracks were already saved into /tmp/pltest_out/Top songs/ along with an archive file. This shows the downloader makes incremental progress even when interrupted by timeout.

## Facts
- Command: download_playlist.sh https://music.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU /tmp/pltest_out mp3
- yt-dlp version 2026.12.12 at /home/davec/.local/bin/yt-dlp
- RC=124 indicates the 150-second timeout was reached before completion
- Partial output: /tmp/pltest_out/.archive.txt and Top songs/14 - My heart goes wild.mp3/.webm, 13 - Lifetime love.mp3, 12 - I Keep Dialing.mp3
- Log written to /home/davec/.hermes/cache/scratch/ytdlp_playlist.MnLQjX.log
- Tool wrapper exit_code was 0 despite RC=124

## Concepts
- yt-dlp
- YouTube Music playlist download
- timeout handling
- download archive

## Files
- `/tmp/pltest_out`
- `/home/davec/.local/bin/download_playlist.sh`
- `/home/davec/.local/bin/yt-dlp`

_Importance: 4 · Confidence: 1_
