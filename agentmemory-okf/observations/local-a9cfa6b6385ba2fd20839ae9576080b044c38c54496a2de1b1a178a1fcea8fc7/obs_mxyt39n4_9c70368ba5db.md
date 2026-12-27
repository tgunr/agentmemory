---
type: CommandRun
title: Inspected yt-dlp playlist download logs
description: Viewed head/tail of two scratch log files for YouTube Music playlist downloads
resource: agentmemory://observation/obs_mxyt39n4_9c70368ba5db
tags: ["yt-dlp playlist download", "download archive deduplication", "YouTube Music playlist", "commandrun"]
timestamp: 2026-12-22T14:35:38.512273+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A terminal command inspected yt-dlp log files to check the status of a YouTube Music playlist download. The playlist "Top songs" had 118 items, nearly all already archived and skipped. This confirms the download workflow is functioning and the archive is preventing redundant downloads.

## Facts
- Terminal command ran head/tail on /home/davec/.hermes/cache/scratch/ytdlp_playlist.SW6Xwo.log and ytdlp_playlist.MnLQjX.log
- Command completed successfully with status ok and no error (duration 581ms)
- yt-dlp processed YouTube Music playlist https://music.youtube.com/playlist?list=OLAK5uy_mXzjpnNAyJgeZeTE6brW7QM13NfUzm0vU, redirected to www.youtube.com
- Playlist named "Top songs" contains 118 items
- Most videos were skipped because already recorded in the archive
- Task ID: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7

## Concepts
- yt-dlp playlist download
- download archive deduplication
- YouTube Music playlist

## Files
- `/home/davec/.hermes/cache/scratch/ytdlp_playlist.SW6Xwo.log`
- `/home/davec/.hermes/cache/scratch/ytdlp_playlist.MnLQjX.log`

_Importance: 3 · Confidence: 1_
