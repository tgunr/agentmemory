---
type: CommandRun
title: Audio analysis of /tmp/youandi.wav with librosa
description: Terminal Python script extracted tempo, chroma, energy, and spectral centroid
resource: agentmemory://observation/obs_mtnb3ijy_560353c2ddee
tags: ["librosa", "audio analysis", "tempo detection", "chroma feature", "spectral centroid", "RMS energy", "commandrun"]
timestamp: 2026-09-04T18:47:39.690584+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

A Python script using librosa analyzed the audio file /tmp/youandi.wav to extract musical and acoustic features. It detected a tempo of 123 BPM, identified A/E/F# as dominant pitch classes, charted RMS energy across 240 seconds of audio, and measured a bright average spectral centroid of 3103 Hz. The command completed successfully with exit code 0.

## Facts
- Analyzed /tmp/youandi.wav at sr=22050, mono=True
- Tempo: 123.0 BPM
- Chroma ranking: A (0.57), E (0.55), F# (0.51), C# (0.49), B (0.44)
- RMS energy profile printed in 10s bins from 0s to 230s, values roughly 0.09-0.15
- Avg spectral centroid: 3103 Hz (classified as bright, >2000 Hz)
- Exit code 0, no errors

## Concepts
- librosa
- audio analysis
- tempo detection
- chroma feature
- spectral centroid
- RMS energy

## Files
- `/tmp/youandi.wav`

_Importance: 5 · Confidence: 1_
