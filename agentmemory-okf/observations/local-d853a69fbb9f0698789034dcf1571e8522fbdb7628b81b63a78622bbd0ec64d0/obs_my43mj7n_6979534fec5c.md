---
type: CommandRun
title: ffprobe audio file probe failed due to unsupported head -z flag
description: macOS head does not support -z option for null-delimited input
resource: agentmemory://observation/obs_my43mj7n_6979534fec5c
tags: ["macOS CLI incompatibility", "null-delimited file listing", "ffprobe audio metadata", "commandrun"]
timestamp: 2026-12-26T07:29:24.419328+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

The command was intended to sample up to 40 audio files and report their format/bitrate, but macOS's head utility lacks the -z (null-delimited) flag, causing the pipeline to error out. No ffprobe data was produced. A compatible approach (e.g., GNU head via ghead, or awk/sed handling) is needed.

## Facts
- Command attempted to find .m4a/.mp3 files under Music/ and probe each with ffprobe for bit_rate and format_name
- Failed at `head -z -n 40` with error: head: invalid option -- z
- Working directory: /Volumes/alpha/media/itunes/Music/Media.localized
- Exit code 0 (pipeline swallowed failure)

## Concepts
- macOS CLI incompatibility
- null-delimited file listing
- ffprobe audio metadata

## Files
- `/Volumes/alpha/media/itunes/Music/Media.localized`

_Importance: 3 · Confidence: 1_
