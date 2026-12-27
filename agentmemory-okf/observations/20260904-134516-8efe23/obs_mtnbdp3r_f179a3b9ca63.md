---
type: CommandRun
title: Demucs audio stem separation command failed with exit code 255
description: Running python3 -m demucs on /tmp/youandi.wav
resource: agentmemory://observation/obs_mtnbdp3r_f179a3b9ca63
tags: ["audio source separation", "Demucs", "Python module execution", "commandrun"]
timestamp: 2026-09-04T18:55:34.737917+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 4
confidence: 1
---
# Summary

A Demucs audio source separation command was executed on /tmp/youandi.wav to produce separated stems in /tmp/youandi_stems. The command exited with code 255, indicating failure, but no error message was captured since the output field was empty and error was null.

## Facts
- Command: cd /tmp && python3 -m demucs -o /tmp/youandi_stems /tmp/youandi.wav 2>&1 | tail -10
- Exit code: 255
- Output: empty
- Timeout: 600 seconds

## Concepts
- audio source separation
- Demucs
- Python module execution

## Files
- `/tmp/youandi.wav`
- `/tmp/youandi_stems`

_Importance: 4 · Confidence: 1_
