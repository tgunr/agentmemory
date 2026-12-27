---
type: CommandRun
title: Copied HTDemucs audio stems to Music directory
description: Terminal command organized separated stems and full mix for "youandi"
resource: agentmemory://observation/obs_mtnbey2s_3a139f987ad4
tags: ["audio source separation", "HTDemucs", "music stems", "commandrun"]
timestamp: 2026-09-04T18:56:33.023444+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

An HTDemucs source separation run produced four stems (bass, drums, other, vocals) in a temp directory. The command copied those stems plus the original full mix into /Users/davec/Music/You and I - stems/ for archival, verifying success with a directory listing.

## Facts
- Command listed /tmp/youandi_stems/htdemucs/youandi/ containing bass.wav, drums.wav, other.wav, vocals.wav (each 42,025,580 bytes)
- Created directory /Users/davec/Music/You and I - stems/
- Copied all four .wav stems and /tmp/youandi.wav as youandi-fullmix.wav (45,742,158 bytes) into the destination
- Final ls confirmed 5 files in destination: bass.wav, drums.wav, other.wav, vocals.wav, youandi-fullmix.wav
- Exit code 0, no errors

## Concepts
- audio source separation
- HTDemucs
- music stems

## Files
- `/tmp/youandi_stems/htdemucs/youandi/bass.wav`
- `/tmp/youandi_stems/htdemucs/youandi/drums.wav`
- `/tmp/youandi_stems/htdemucs/youandi/other.wav`
- `/tmp/youandi_stems/htdemucs/youandi/vocals.wav`
- `/tmp/youandi.wav`
- `/Users/davec/Music/You and I - stems/bass.wav`
- `/Users/davec/Music/You and I - stems/drums.wav`
- `/Users/davec/Music/You and I - stems/other.wav`
- `/Users/davec/Music/You and I - stems/vocals.wav`
- `/Users/davec/Music/You and I - stems/youandi-fullmix.wav`

_Importance: 5 · Confidence: 1_
