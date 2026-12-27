---
type: CommandRun
title: Extract audio from Ring_Barn_Stitched_Fixed.mp4 via ffmpeg
description: Converted 48m30s video to mono 16kHz WAV at /tmp/barn_audio.wav
resource: agentmemory://observation/obs_mu1f23ym_c8afbbc99f98
tags: ["ffmpeg audio extraction", "audio preprocessing for transcription", "commandrun"]
timestamp: 2026-09-14T15:47:19.049682+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 4
confidence: 1
---
# Summary

Used ffmpeg to extract and downsample the audio track from the Ring_Barn_Stitched_Fixed.mp4 video into a mono 16 kHz PCM WAV file at /tmp/barn_audio.wav. The ~48.5 minute audio is suitable for downstream speech recognition/transcription tasks.

## Facts
- Input video: /Users/davec/Downloads/Evection/Ring_Barn_Stitched_Fixed.mp4
- Output audio: /tmp/barn_audio.wav
- Codec pcm_s16le, sample rate 16000 Hz, 1 channel (mono)
- Duration 00:48:29.94, output size 90065 KiB (~90 MB)
- Completed in ~1.4s at ~2000x speed, exit code 0

## Concepts
- ffmpeg audio extraction
- audio preprocessing for transcription

## Files
- `/Users/davec/Downloads/Evection/Ring_Barn_Stitched_Fixed.mp4`
- `/tmp/barn_audio.wav`

_Importance: 4 · Confidence: 1_
