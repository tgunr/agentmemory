---
type: CommandRun
title: Audio rhythm analysis of youandi.wav
description: librosa beat/onset/STFT feature extraction on /tmp/youandi.wav
resource: agentmemory://observation/obs_mtnb3xat_3ed8b3510272
tags: ["librosa", "audio feature extraction", "beat tracking", "HPSS (harmonic-percussive source separation)", "onset detection", "STFT frequency bands", "rhythm analysis", "backbeat", "commandrun"]
timestamp: 2026-09-04T18:47:58.801219+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

A Python script analyzed /tmp/youandi.wav with librosa to characterize its rhythm and timbre. Results show a clear backbeat pattern (kick energy strongest on beats 2 and 4), no offbeat/house emphasis (ratio 0.78), moderate percussive density (3.93 onsets/sec), and very low mid/harmonic energy indicating minimal vocal presence. This matters for determining the track's genre feel and production characteristics.

## Facts
- On-beat onset strength: 8.65; Off-beat (8th) strength: 6.71; Ratio off/on: 0.78 (no offbeat/house emphasis, threshold >1.1)
- Kick-band energy by bar beat (1-indexed): beat 1: 59, beat 2: 355, beat 3: 70, beat 4: 405 — strong backbeat on beats 2 and 4
- Snare-band energy by bar beat: beat 1: 522, beat 2: 442, beat 3: 607, beat 4: 503 — snare present throughout, slightly stronger on 1 and 3
- Mid/harmonic energy (300-3000 Hz): 2 — very low, suggesting minimal vocal presence
- Percussive onsets/sec: 3.93 — moderately dense (sparse=1-2, dense=4+)
- Script used librosa.effects.hpss, librosa.beat.beat_track, librosa.onset.onset_strength/detect, and STFT frequency-band analysis at sr=22050

## Concepts
- librosa
- audio feature extraction
- beat tracking
- HPSS (harmonic-percussive source separation)
- onset detection
- STFT frequency bands
- rhythm analysis
- backbeat

## Files
- `/tmp/youandi.wav`

_Importance: 5 · Confidence: 1_
