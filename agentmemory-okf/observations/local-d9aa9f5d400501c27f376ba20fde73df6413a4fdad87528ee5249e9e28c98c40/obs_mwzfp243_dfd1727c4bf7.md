---
type: file_write
title: Write TestSpeech.swift for speech recognition diagnostics
description: Tests SFSpeechRecognizer URL-based recognition with 4-second audio recording
resource: agentmemory://observation/obs_mwzfp243_dfd1727c4bf7
tags: ["SFSpeechRecognizer", "AVAudioEngine", "speech recognition diagnostics", "file_write"]
timestamp: 2026-11-27T20:28:44.403797+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

A diagnostic Swift script was written to test whether macOS speech recognition works at all using the URL-based recognition path. It records 4 seconds of microphone audio, saves it as a WAV file, then attempts recognition via SFSpeechURLRecognitionRequest. This is a troubleshooting step to isolate whether recognition failures are due to the API approach or system-level issues.

## Facts
- File written to /tmp/categorize-panel/TestSpeech.swift
- Tests SFSpeechRecognizer authorization, availability, and on-device support
- Records 4 seconds of audio via AVAudioEngine to /tmp/speech_test.wav (16kHz, mono, 16-bit PCM)
- Uses SFSpeechURLRecognitionRequest to recognize recorded file
- Command completed successfully (status ok, no error)

## Concepts
- SFSpeechRecognizer
- AVAudioEngine
- speech recognition diagnostics

## Files
- `/tmp/categorize-panel/TestSpeech.swift`

_Importance: 5 · Confidence: 1_
