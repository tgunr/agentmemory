---
type: FileRead
title: Connect.swift client session bootstrap (lines 20-70)
description: Config parsing and session creation in freefall-client
resource: agentmemory://observation/obs_mxxh96vu_62ac810c985f
tags: ["CLI argument parsing", "session bootstrap", "TTS configuration", "capture mode", "fileread"]
timestamp: 2026-12-21T16:16:33.306897+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

Lines 20-70 of Connect.swift handle CLI argument parsing into a Config, validation of mode/capture constraints, TTS and overlay setup, then construct the ClientSession. Microphone sending is explicitly disabled for this public client.

## Facts
- Read /Users/davec/Work/freefall/app/Sources/freefall-client/Connect.swift lines 20-70
- Parses CLI config: mode, driveConsent, targetApp, capture mode (screen|app), confirmations, maxFPS, cropToTarget, captureEnabled, autoConfirm, flyToTargets, interruptOnUserInput, pointerTolerance, speakLive
- cfg.sendsMicrophone is hardcoded false; client never opens microphone (public #1182)
- TTS options: off (default), system, openai; openai reads OPENAI_API_KEY from environment
- drive mode requires --drive-consent flag; app capture requires --target-app
- OverlayController shown when --overlay flag present
- Creates ClientSession(config:cfg, overlay:overlay) with logging callback printing timestamps

## Concepts
- CLI argument parsing
- session bootstrap
- TTS configuration
- capture mode

## Files
- `/Users/davec/Work/freefall/app/Sources/freefall-client/Connect.swift`

_Importance: 4 · Confidence: 1_
