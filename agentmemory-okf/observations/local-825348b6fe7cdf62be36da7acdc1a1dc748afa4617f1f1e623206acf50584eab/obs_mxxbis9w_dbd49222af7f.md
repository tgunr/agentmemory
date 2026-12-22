---
type: CommandRun
title: Freefall app STT/config inspected via defaults and process args
description: macOS defaults for ai.freefall.app and running CLI process command line
resource: agentmemory://observation/obs_mxxbis9w_dbd49222af7f
tags: ["macOS defaults configuration", "speech-to-text (STT) configuration", "freefall.cli serve", "音声認識 / STT 設定", "commandrun"]
timestamp: 2026-12-21T13:36:03.236832+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Inspected the Freefall app's macOS defaults and the running server process to confirm speech-to-text and provider settings. The app uses the Kilo provider with the kilo-auto/efficient model, Whisper Turbo STT, English voice language, local voice enabled, and capture mode set to screen/drive mode. The running CLI matches these settings exactly.

## Facts
- captureMode = screen; mode = drive; model = kilo-auto/efficient; provider = Kilo
- speechModel = whisper:turbo; voiceLanguage = en; voiceLocal = 1
- Running process: python -m freefall.cli serve --host 127.0.0.1 --port 8765 --app-provider kilo:kilo-auto/efficient --stt whisper:turbo --stt-language en
- Command exit code 0, duration 1145 ms, no error

## Concepts
- macOS defaults configuration
- speech-to-text (STT) configuration
- freefall.cli serve
- 音声認識 / STT 設定

## Files
- `/Users/davec/Work/freefall/.venv/bin/python`

_Importance: 5 · Confidence: 1_
