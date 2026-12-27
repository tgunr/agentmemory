---
type: CommandRun
title: Analyze iTunes library export against disk files for match/purchase status
description: Python script in /tmp/hermes-music comparing library_export.xml and disk_files.json
resource: agentmemory://observation/obs_my44qq9i_f2df87dd670b
tags: ["iTunes library export", "music file matching", "matched vs purchased tracks", "bitrate distribution", "commandrun"]
timestamp: 2026-12-26T08:00:39.798761+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

A Python script compared an iTunes library XML export against a JSON inventory of disk files, normalizing titles and artists to classify each file's library status. Results show 567 of 946 disk files correspond to Matched or Purchased tracks (566 distinct tracks), with the majority being .m4a files at 256 or 288 kbps. 88 files had no library match and 3 were video files.

## Facts
- 946 total disk files analyzed
- Status distribution: Purchased 353, Matched 214, Subscription 145, Uploaded 125, NoLibMatch 88, Other 17, video 3, LocalFile 1
- 567 disk files map to Matched or Purchased library tracks
- 566 distinct matched/purchased library tracks have existing disk files
- Bitrate distribution: .m4a at 256 kbps (269), 288 kbps (254), 320 kbps (27); plus .m4p and .mp3 variants
- Script normalized titles/artists and matched by (artist, name) then by name alone
- Working directory: /tmp/hermes-music; inputs: library_export.xml, disk_files.json

## Concepts
- iTunes library export
- music file matching
- matched vs purchased tracks
- bitrate distribution

## Files
- `/tmp/hermes-music/library_export.xml`
- `/tmp/hermes-music/disk_files.json`

_Importance: 5 · Confidence: 1_
