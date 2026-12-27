---
type: CommandRun
title: Plex music matching logs queried via journalctl
description: Debugging incorrect Rockin' Jukebox song matches in Plex Media Server
resource: agentmemory://observation/obs_mxyua3ci_5ead869dab1e
tags: ["Plex Media Server", "music metadata matching", "journalctl log analysis", "FFmpeg media decoding", "commandrun"]
timestamp: 2026-12-22T15:08:56.562769+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Queried Plex Media Server systemd journal logs to investigate why Rockin' Jukebox tracks are being incorrectly matched to a single wrong song ("Storm in my heart"). The logs confirm a systematic metadata matching bug where multiple distinct tracks all resolve to the same incorrect candidate UUID. Recent FFmpeg lines show media decoding is still active, suggesting the server is operational but music identification is broken.

## Facts
- Command searched Plex Media Server journalctl logs for Rockin' Jukebox match entries from the last 3 minutes
- Plex repeatedly suggests wrong match "Rockin' Jukebox - Storm in my heart" (UUID f8f7e485-3092-4b5c-9aad-b6399345516e) for multiple different songs
- Affected songs include: Don't say goodbye, Every Beat Belongs To You, Every time I see your eyes, Flowers for You, Forever in your eyes, Forever in your heart
- Log entries show Read data (-1) followed by Finding matches and Candidate matching the wrong track
- Recent FFmpeg decode activity observed at 09:08:55 indicating ongoing media processing
- Host: pve, Plex service: plexmediaserver, command executed with sudo

## Concepts
- Plex Media Server
- music metadata matching
- journalctl log analysis
- FFmpeg media decoding

## Files
- `/var/log/journal`

_Importance: 5 · Confidence: 1_
