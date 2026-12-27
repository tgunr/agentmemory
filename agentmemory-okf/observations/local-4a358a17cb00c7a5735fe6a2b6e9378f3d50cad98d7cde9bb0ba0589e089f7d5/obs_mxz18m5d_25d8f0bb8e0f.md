---
type: CommandRun
title: Checked ytdlp scratch logs and media archive state
description: Terminal command listing ytdlp playlist logs and newmusic archive
resource: agentmemory://observation/obs_mxz18m5d_25d8f0bb8e0f
tags: ["ytdlp scratch cache logging", "media archive tracking", "YouTube download archive", "commandrun"]
timestamp: 2026-12-22T18:23:44.929335+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

A terminal command inspected ytdlp scratch logs and the newmusic media archive to verify download state. It found four active playlist log files and confirmed three previously archived YouTube video IDs in .archive.txt, indicating the media pipeline is tracking downloaded content.

## Facts
- Four ytdlp_playlist log files exist in ~/.hermes/cache/scratch/ (MnLQjX, SW6Xwo, USq0ol, Vqh5AI)
- /Volumes/alpha/media/newmusic/ directory listing shows .archive.txt (2880 bytes, owned by davec:davec), directory owned by plex:plex
- .archive.txt last 3 lines archive YouTube IDs: x2UO9uC13E4, 4CgnWCFuFn0, W9HQWG4NSsE
- Command exit code was 0 with no error

## Concepts
- ytdlp scratch cache logging
- media archive tracking
- YouTube download archive

## Files
- `/home/davec/.hermes/cache/scratch/ytdlp_playlist.*.log`
- `/Volumes/alpha/media/newmusic/.archive.txt`

_Importance: 3 · Confidence: 1_
