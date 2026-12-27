---
type: file_edit
title: Patch download_playlist.sh unavailable-video regex
description: Updated YouTube error classification in the playlist download script
resource: agentmemory://observation/obs_mxz1urzw_b2622e14e1b9
tags: ["shell script patching", "grep -ciE regex", "YouTube video unavailable error detection", "playlist download script", "file_edit"]
timestamp: 2026-12-22T18:40:58.940823+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 4
confidence: 1
---
# Summary

A patch added a missing YouTube unavailable-video phrase to the script's error-count regex. This helps classify unavailable videos separately from real download errors, reducing false error counts.

## Facts
- Patch applied successfully to /home/davec/.local/bin/download_playlist.sh.
- The grep -ciE pattern now includes video is unavailable alongside video unavailable, video is not available, not available in your country, private video, has been removed, members-only, sign in to confirm your age, and join this channel.
- The script counts unavailable log lines from ERROR: entries and computes real_errors as errors_total minus unavailable.
- The tool warned that the file was modified since it was last read, possibly by an external edit or unrecorded writer; re-read before further writes.
- Lint was skipped because no linter is configured for .sh files.

## Concepts
- shell script patching
- grep -ciE regex
- YouTube video unavailable error detection
- playlist download script

## Files
- `/home/davec/.local/bin/download_playlist.sh`

_Importance: 4 · Confidence: 1_
