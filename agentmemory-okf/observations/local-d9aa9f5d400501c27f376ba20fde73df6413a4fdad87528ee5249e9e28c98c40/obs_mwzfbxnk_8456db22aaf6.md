---
type: CommandRun
title: macOS log query for SpeechRecognition/TCC permission activity
description: post_tool_call hook output from terminal command execution
resource: agentmemory://observation/obs_mwzfbxnk_8456db22aaf6
tags: ["macOS TCC (Transparency Consent and Control)", "SpeechRecognition microphone permissions", "log show predicate unified logging", "com.apple.SpeechRecognitionCore.brokerd", "AVControlCenterModules mic modes", "commandrun"]
timestamp: 2026-11-27T20:18:32.096910+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to investigate macOS TCC (Transparency, Consent, and Control) permission activity for speech recognition and microphone access. The logs reveal that com.apple.SpeechRecognitionCore.brokerd was active with the microphone module enabled in ControlCenter, though mic modes were empty and disabled. This indicates the system was processing speech recognition activity but no microphone permission prompt appeared in the captured window.

## Facts
- Command used `log show --predicate` to search macOS unified logs for tccd process and SpeechRecognition/Microphone TCC service messages over the last 2 minutes
- First predicate (process == "tccd" AND "categorize") returned no visible output before the === separator
- Second predicate found ControlCenter[773] logging AVControlCenterModules activity for bundleID com.apple.SpeechRecognitionCore.brokerd
- Log shows microphone module active:1, videoEffectsShouldBeShown:1, micModesShouldBeShown:1 for SpeechRecognitionCore.brokerd
- Mic modes entry: supportedModes: [], unsupported: [], hidden: [], enabled: false, _mode: standard
- Command completed with exit_code 0, no error, duration 2581ms

## Concepts
- macOS TCC (Transparency Consent and Control)
- SpeechRecognition microphone permissions
- log show predicate unified logging
- com.apple.SpeechRecognitionCore.brokerd
- AVControlCenterModules mic modes

## Files
- `terminal command (no file path)`

_Importance: 5 · Confidence: 1_
