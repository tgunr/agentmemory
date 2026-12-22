---
type: CommandRun
title: Downloaded and converted YouTube audio to /tmp/youandi.wav
description: yt-dlp audio extraction of YouTube video F1TSDk1p5X4 succeeded
resource: agentmemory://observation/obs_mtnb2uiy_2097b122f5e4
tags: ["yt-dlp", "audio extraction", "WAV format", "YouTube download", "commandrun"]
timestamp: 2026-09-04T18:47:08.550062+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 3
confidence: 1
---
# Summary

The command used yt-dlp to download a YouTube video and extract its audio as a WAV file at /tmp/youandi.wav. The extraction succeeded and the temporary webm source was removed, leaving only the audio file. This provides a local WAV artifact for downstream processing.

## Facts
- Used yt-dlp with -x (extract audio), --audio-format wav, and output template youandi.%(ext)s
- Source URL: https://www.youtube.com/watch?v=F1TSDk1p5X4
- Original video was deleted after extraction (only the WAV remains unless -k is used)
- Output file /tmp/youandi.wav is 45,742,158 bytes, owned by davec with wheel group
- Command exited with code 0

## Concepts
- yt-dlp
- audio extraction
- WAV format
- YouTube download

## Files
- `/tmp/youandi.wav`

_Importance: 3 · Confidence: 1_
