---
type: CommandRun
title: Check default audio input device on macOS
description: Debugging speech recognition / audio input availability
resource: agentmemory://observation/obs_mwzfjo8m_157b4f647729
tags: ["macOS audio input", "SFSpeechRecognizer", "system_profiler SPAudioDataType", "default input device", "commandrun"]
timestamp: 2026-11-27T20:24:33.142037+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 3
confidence: 1
---
# Summary

A diagnostic command checked the macOS default audio input device. The AppleScript approach failed with a syntax error, but system_profiler confirmed an active default input device: a JOUNIVO microphone with 2 input channels. This indicates audio hardware is present and set as default input, relevant for SFSpeechRecognizer availability debugging.

## Facts
- osascript syntax error: "Expected ',' but found identifier" — the AppleScript query for default input device name failed
- system_profiler SPAudioDataType reports a Default Input Device: Yes, with 2 Input Channels, Manufacturer: JOUNIVO
- Exit code 0 — command completed despite osascript error (suppressed via || true)

## Concepts
- macOS audio input
- SFSpeechRecognizer
- system_profiler SPAudioDataType
- default input device

_Importance: 3 · Confidence: 1_
