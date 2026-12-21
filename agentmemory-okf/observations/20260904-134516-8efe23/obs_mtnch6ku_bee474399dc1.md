---
type: decision
title: Created song-reverse-engineering skill (media category)
description: skill_manage create operation captured end-to-end audio-to-MIDI pipeline
resource: agentmemory://observation/obs_mtnch6ku_bee474399dc1
tags: ["audio analysis", "stem separation", "MIDI conversion", "music production", "librosa", "demucs", "basic-pitch", "GarageBand", "decision"]
timestamp: 2026-09-04T19:26:16.933461+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

A comprehensive song reverse-engineering skill was created, documenting a validated pipeline for converting reference audio into analyzable stems and MIDI. It covers tool-specific pitfalls (Python version, TensorFlow Keras compatibility) and includes a worked 1950s rock'n'roll example, making it a reusable knowledge asset for music analysis and remix workflows.

## Facts
- Skill "song-reverse-engineering" v1.0.0 created in category "media" via skill_manage
- Pipeline: yt-dlp/ffmpeg fetch → librosa analysis (tempo, key via Krumhansl-Schmuckler, structure/brightness) → demucs stem splitting → basic-pitch MIDI conversion → GarageBand DAW
- Python 3.12 venv required for basic-pitch; Python 3.13 breaks numpy 1.23.5 build
- TF_USE_LEGACY_KERAS=1 required before importing TF to load basic-pitch saved model
- Worked example: "You and I" by Rockin' Jukebox — 123 BPM, A major (KS 0.915), backbeat 2 & 4, bright master (~3.1 kHz centroid)
- Stems and MIDI stored at ~/Music/You and I - stems/ (+ midi/)

## Concepts
- audio analysis
- stem separation
- MIDI conversion
- music production
- librosa
- demucs
- basic-pitch
- GarageBand
- Suno
- 逆工程歌曲

## Files
- `~/Music/You and I - stems/`

_Importance: 5 · Confidence: 1_
