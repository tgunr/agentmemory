---
type: CommandRun
title: Scanned two media roots, probed 946 files with ffprobe
description: Inventory of iTunes/Music libraries saved to disk_files.json
resource: agentmemory://observation/obs_my44k4lp_9e77bc2558ee
tags: ["ffprobe metadata extraction", "media library inventory", "Apple ID (apID) detection", "iTunes Music library scan", "commandrun"]
timestamp: 2026-12-26T07:55:31.789608+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

A Python scan script walked both iTunes/Music media directories, collected 946 audio/video files, and probed each with ffprobe for format, codec, bitrate, duration, and metadata tags. It also recorded file size, mtime, and whether an apID (Apple account) marker appears in the file header. All results were saved to /tmp/hermes-music/disk_files.json for downstream analysis.

## Facts
- Scanned roots: /Volumes/alpha/media/itunes/Music/Media.localized and /Users/davec/Music/Music/Media.localized
- Found 946 media files with extensions m4a, mp3, m4p, aiff, flac, wav, m4v, mov, mp4
- Each file probed with ffprobe for format, bit_rate, duration, codec, and tags (title, artist, album)
- Checked first 4096 bytes of each file for 'apID' marker (Apple ID/account presence)
- Results written to /tmp/hermes-music/disk_files.json
- Completed in ~28s using 16-thread pool; exit code 0, no errors

## Concepts
- ffprobe metadata extraction
- media library inventory
- Apple ID (apID) detection
- iTunes Music library scan

## Files
- `/tmp/hermes-music/scan_disk.py`
- `/tmp/hermes-music/disk_files.json`
- `/Volumes/alpha/media/itunes/Music/Media.localized`
- `/Users/davec/Music/Music/Media.localized`

_Importance: 5 · Confidence: 1_
