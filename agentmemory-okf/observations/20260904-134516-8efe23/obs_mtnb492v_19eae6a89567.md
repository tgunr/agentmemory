---
type: CommandRun
title: Audio key detection via Krumhansl-Schmuckler algorithm
description: Analyzed /tmp/youandi.wav using librosa chroma features
resource: agentmemory://observation/obs_mtnb492v_19eae6a89567
tags: ["Krumhansl-Schmuckler key detection", "chroma feature extraction", "librosa audio analysis", "音楽キー検出", "commandrun"]
timestamp: 2026-09-04T18:48:14.067456+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

A Python script used librosa to extract chroma features from /tmp/youandi.wav and applied the Krumhansl-Schmuckler key detection algorithm by correlating the chroma profile against major and minor key templates. The analysis identified A major as the most likely key with a correlation of 0.915, followed by F# minor. This demonstrates automated music key estimation using chroma-based template matching.

## Facts
- Command ran in /tmp using Python 3 with librosa and numpy libraries
- Loaded /tmp/youandi.wav at 22050 Hz sample rate, mono channel
- Computed mean chroma CQT features across 12 pitch classes
- Correlated chroma profile against Krumhansl-Schmuckler major and minor key templates
- Top key candidate: A major with correlation 0.915
- Other candidates: F# minor (0.776), E major (0.643), C# minor (0.565)
- Exit code 0, no errors

## Concepts
- Krumhansl-Schmuckler key detection
- chroma feature extraction
- librosa audio analysis
- 音楽キー検出

## Files
- `/tmp/youandi.wav`

_Importance: 5 · Confidence: 1_
