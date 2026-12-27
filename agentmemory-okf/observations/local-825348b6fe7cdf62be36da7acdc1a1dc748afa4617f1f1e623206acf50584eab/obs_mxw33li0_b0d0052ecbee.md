---
type: CommandRun
title: Freefall relaunch with TCC permission resets
description: Restarted Freefall and cleared ScreenCapture/Accessibility TCC grants; readiness still reports both permissions missing
resource: agentmemory://observation/obs_mxw33li0_b0d0052ecbee
tags: ["macOS TCC permissions", "ScreenCapture", "Accessibility", "tccutil reset", "freefall CLI local server", "readiness.json", "commandrun"]
timestamp: 2026-12-20T16:52:31.512253+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 6
confidence: 1
---
# Summary

Freefall was restarted after clearing its ScreenCapture and Accessibility TCC entries so the OS would re-prompt for permissions. The app and its local CLI server came up, but the readiness probe still shows screen recording and accessibility as ungranted, meaning screen frame capture is not yet working. This is the state to fix by granting the two permissions (or re-approving them).

## Facts
- Killed existing Freefall processes with pkill -x Freefall and relaunched /Applications/Freefall.app via open -a with a minimal env (HOME and PATH preserved).
- Ran tccutil reset for ScreenCapture and Accessibility on ai.freefall.app; both reported successfully (duplicated lines in output).
- Processes running: PID 19142 /Applications/Freefall.app/Contents/MacOS/Freefall and PID 19146 python -m freefall.cli serve --host 127.0.0.1 --port 8765 --app-provider kilo:kilo-auto/efficient.
- readiness.json shows accessibility=false, screen_recording=false, screen_frames_seen=false, microphone=allowed, provider=Kilo, model_key=saved.
- readiness.json problems list: ["screen-recording", "accessibility"].

## Concepts
- macOS TCC permissions
- ScreenCapture
- Accessibility
- tccutil reset
- freefall CLI local server
- readiness.json

## Files
- `/Applications/Freefall.app`
- `$HOME/Library/Application Support/Freefall/readiness.json`

_Importance: 6 · Confidence: 1_
