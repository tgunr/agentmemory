---
type: Error
title: Apple Music playlist query command blocked (timeout)
description: osascript command to sample tracks from 5 Apple Music playlists timed out without user consent
resource: agentmemory://observation/obs_my44c1f5_b5463bf558ea
tags: ["Apple Music automation", "osascript", "command timeout", "user consent", "error"]
timestamp: 2026-12-26T07:49:14.417089+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

An osascript-based query of Apple Music playlist tracks was attempted but blocked due to a 10-minute timeout with no user consent. No command output or file was produced. The workflow must stop and wait for user response before further action.

## Facts
- Command attempted to iterate over playlists "Download Matches", "Downloaded Matches", "Purchased", "Uploaded", "Download Apple Music" in Apple Music app via osascript
- Requested properties: name, artist, album, kind, size, bit rate, cloud status for tracks 1 thru 40 of each playlist
- Command timed out after 10 minutes (600227 ms) without user response
- Status: blocked, exit code -1, no output produced
- Intended output file: /tmp/hermes-music/playlist_samples.txt

## Concepts
- Apple Music automation
- osascript
- command timeout
- user consent

## Files
- `/tmp/hermes-music/playlist_samples.txt`

_Importance: 4 · Confidence: 1_
