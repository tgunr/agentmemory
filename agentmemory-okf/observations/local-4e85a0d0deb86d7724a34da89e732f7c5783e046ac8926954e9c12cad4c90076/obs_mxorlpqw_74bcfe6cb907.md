---
type: CommandRun
title: Inspect categorize-voice.log and crash reports
description: Investigating task timeouts and audio processing failures
resource: agentmemory://observation/obs_mxorlpqw_74bcfe6cb907
tags: ["audio processing timeout", "on-device speech recognition", "AVAudioFormat", "voice categorization", "commandrun"]
timestamp: 2026-12-15T13:56:18.200122+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 5
confidence: 1
---
# Summary

The user ran terminal commands to inspect the recent history of the categorize-voice application. The logs indicate a recurring issue where voice-to-text tasks are timing out without producing a transcript, despite the audio engine and recognizer appearing to start correctly.

## Facts
- The application 'categorize-voice' is experiencing consistent timeouts during voice tasks.
- Logs show 'Task finished. success=false, matched=false, lastTranscript='\\' after timeouts.
- Audio input configuration: 1 channel, 48000 Hz, Float32.
- Speech recognizer is available and on-device (status 3).
- The logs reveal repeated patterns of 'Task created' followed by 'Timeout' approximately 8-9 seconds later.

## Concepts
- audio processing timeout
- on-device speech recognition
- AVAudioFormat
- voice categorization

## Files
- `~/.hermes/cache/scratch/categorize-voice.log`

_Importance: 5 · Confidence: 1_
